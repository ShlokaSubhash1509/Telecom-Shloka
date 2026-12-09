"""Telecom dashboard: mobile phone price analysis.

Analyses how specifications (RAM, battery, features) relate to phone price
and saves a dashboard with four KPI cards and four charts.
"""
from pathlib import Path

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt  # noqa: E402
import matplotlib.ticker as mticker  # noqa: E402
import numpy as np  # noqa: E402
import pandas as pd  # noqa: E402

ROOT = Path(__file__).resolve().parent
DATA_DIR = ROOT / "data"
OUTPUT_DIR = ROOT / "outputs"


def kpi_row(fig, kpis, face, edge, y=0.845, height=0.085):
    """Draw a row of KPI cards across the top of the figure."""
    width, gap, start = 0.215, 0.02, 0.04
    for i, (label, value) in enumerate(kpis):
        x = start + i * (width + gap)
        fig.patches.append(plt.Rectangle((x, y), width, height, transform=fig.transFigure,
                                         facecolor=face, edgecolor=edge, lw=1.5))
        fig.text(x + width / 2, y + 0.06, label, ha="center", fontsize=10,
                 fontweight="bold", color="#444")
        fig.text(x + width / 2, y + 0.015, value, ha="center", fontsize=19,
                 fontweight="bold", color=edge)


def tidy_axes(fig):
    """Remove the top and right borders from every chart."""
    for ax in fig.axes:
        for side in ("top", "right"):
            ax.spines[side].set_visible(False)


def save(fig, name):
    """Save the figure as PNG and PDF in the outputs folder."""
    OUTPUT_DIR.mkdir(exist_ok=True)
    fig.savefig(OUTPUT_DIR / f"{name}.png", dpi=150)
    fig.savefig(OUTPUT_DIR / f"{name}.pdf")
    plt.close(fig)
    print(f"Saved outputs/{name}.png and outputs/{name}.pdf")

GREEN, CORAL, TEAL, DARK = "#0b6e4f", "#c8553d", "#2a9d8f", "#264653"
FEATURES = {"Bluetooth": "Blue", "Wi-Fi": "Wi_Fi", "Touch Screen": "Tch_Scr",
            "External Memory": "Ext_Mem"}
BANDS = ["Under 10K", "10K–25K", "25K–50K", "50K+"]
THOUSANDS = mticker.FuncFormatter(lambda v, _: f"{v / 1000:,.0f}K")


def load() -> pd.DataFrame:
    df = pd.read_csv(DATA_DIR / "Telecom_Dataset.csv").dropna(subset=["PID"])
    df["Price Band"] = pd.cut(df["Price"], [0, 10_000, 25_000, 50_000, 200_000], labels=BANDS)
    return df


def build_dashboard(df: pd.DataFrame) -> None:
    price_by_ram = df.groupby("RAM")["Price"].mean()
    feature_share = pd.Series({name: (df[col] == "yes").mean() for name, col in FEATURES.items()})
    bands = df["Price Band"].value_counts().reindex(BANDS)
    kpis = [
        ("TOTAL PHONES", f"{len(df)}"),
        ("AVERAGE PRICE", f"{df['Price'].mean():,.0f}"),
        ("LOWEST PRICE", f"{df['Price'].min():,}"),
        ("HIGHEST PRICE", f"{df['Price'].max():,}"),
    ]

    fig = plt.figure(figsize=(16, 10.5), facecolor="white")
    fig.suptitle("Telecom Mobile Phone Price Analysis Dashboard", fontsize=20,
                 fontweight="bold", y=0.985, color=DARK)
    kpi_row(fig, kpis, face="#e8f4f1", edge=GREEN)
    gs = fig.add_gridspec(2, 2, left=0.07, right=0.97, top=0.79, bottom=0.09,
                          hspace=0.42, wspace=0.22)

    ax = fig.add_subplot(gs[0, 0])
    bars = ax.bar([f"{int(r)} GB" for r in price_by_ram.index], price_by_ram.values, color=GREEN)
    for bar, value in zip(bars, price_by_ram.values):
        ax.text(bar.get_x() + bar.get_width() / 2, value * 1.01, f"{value / 1000:,.1f}K",
                ha="center", fontweight="bold")
    ax.set(title="Average Price by RAM", xlabel="RAM", ylabel="Average price",
           ylim=(0, price_by_ram.max() * 1.15))
    ax.yaxis.set_major_formatter(THOUSANDS)

    ax = fig.add_subplot(gs[0, 1])
    bars = ax.barh(feature_share.index[::-1], feature_share.values[::-1] * 100, color=CORAL)
    for bar, value in zip(bars, feature_share.values[::-1]):
        ax.text(value * 100 + 1, bar.get_y() + bar.get_height() / 2, f"{value:.0%}",
                va="center", fontweight="bold")
    ax.set(title="Feature Availability (% of Phones)", xlabel="% of phones", xlim=(0, 110))

    ax = fig.add_subplot(gs[1, 0])
    _, _, pct = ax.pie(bands.values, labels=bands.index, startangle=90, pctdistance=0.68,
                       autopct=lambda p: f"{p:.0f}%\n({round(p * len(df) / 100)})",
                       colors=[DARK, TEAL, "#e9c46a", "#f4a261"],
                       wedgeprops=dict(edgecolor="white"), textprops=dict(fontsize=11))
    for text in pct[:2]:
        text.set_color("white")
    for text in pct:
        text.set_fontweight("bold")
    ax.set_title("Phones by Price Band")

    ax = fig.add_subplot(gs[1, 1])
    ax.scatter(df["Bty_Pwr"], df["Price"], s=df["RAM"] * 12, c=TEAL, alpha=0.7, edgecolor=DARK)
    slope, intercept = np.polyfit(df["Bty_Pwr"], df["Price"], 1)
    xs = np.linspace(df["Bty_Pwr"].min(), df["Bty_Pwr"].max(), 50)
    ax.plot(xs, slope * xs + intercept, "--", color=CORAL, lw=1.5, label="Trend")
    ax.set(title="Battery Power vs Price (bubble size = RAM)",
           xlabel="Battery power (mAh)", ylabel="Price")
    ax.yaxis.set_major_formatter(THOUSANDS)
    ax.grid(alpha=0.3)
    ax.legend()

    for a in fig.axes:
        a.title.set_fontweight("bold")
    tidy_axes(fig)
    fig.text(0.5, 0.02, f"Source: Telecom dataset, {len(df)} mobile phones.",
             ha="center", fontsize=10, style="italic")
    save(fig, "Telecom_Dashboard")

    print(f"Correlation with price: RAM {df['Price'].corr(df['RAM']):.2f}, "
          f"battery {df['Price'].corr(df['Bty_Pwr']):.2f}")


if __name__ == "__main__":
    build_dashboard(load())

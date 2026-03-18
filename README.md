# Ad Variety and Session-Level History: Predicting Click-Through Rate

## Problem

A game publisher (EA) runs display ads through a mobile ad network. The question is whether exposing users to a greater variety of ads within a session increases the likelihood they click on the target ad — and whether that within-session behavioral signal is more or less predictive than what we already know about users from their history.

Two practical questions drive this analysis:

1. **Which signal is more valuable for targeting** — a user's in-session ad exposure, or their pre-session behavioral history?
2. **What is the causal effect of ad variety within a session on click-through rate?**

## Key Findings

- **Pre-session user history is significantly more predictive than in-session exposure.** A user's historical click-through rate (`ctruser`) alone accounts for the vast majority of the pre-session signal, outperforming all within-session variables across every model.
- **Ad variety has a positive causal effect on CTR**, increasing from ~9% at one distinct ad to ~17% at six distinct ads seen earlier in the session. The effect plateaus and is not statistically distinguishable beyond 5–6 distinct ads.
- **The best model (XGBoost, full feature set) achieves AUC of 0.666 and RIG of 5.1%**, compared to a within-session-only XGBoost at AUC 0.584 and RIG 1.3%.
- **Targeted buying improves ROI from 351% to 682%.** Buying only the top 5,000 model-ranked impressions more than doubles ROI versus buying all available inventory.
- **Optimal budget allocation:** Given a competing price promotion channel with ROI = 5, the optimal strategy is to buy the top 5,500 impressions ($275) and allocate the remaining $725 to promotions, yielding a blended ROI of 5.47.

![Model Performance Comparison](outputs/model_performance_comparison.png)

## Dataset

The dataset consists of individual ad impression records, split into training (~63K impressions) and test (~21K impressions) sets. Each row represents one impression of EA's ad shown in the 8th slot of a user's mobile session.

**Key variables:**

| Variable | Type | Description |
|---|---|---|
| `click` | Outcome | Whether the user clicked the ad (binary) |
| `variety` | In-session | Number of distinct ads seen in slots 1–7 of the current session |
| `rep` | In-session | Number of times the ad was repeated in the current session |
| `adimpsession` | In-session | Total ad impressions earlier in the session |
| `ctruser` | Pre-session | User's historical click-through rate across all past sessions |
| `varietytotal` | Pre-session | Total distinct ads seen by the user across all prior sessions |
| `imptotal` | Pre-session | Total impressions the user has received historically |
| `adimptotal` | Pre-session | Total ad impressions received historically |

Observed CTR in training data is 11.3%, consistent with the average historical user CTR of 11.6%.

## Methodology

**Experiment design:** For a randomly selected session per active user, EA's ad was shown in the 8th impression slot. Ads shown in the first seven slots were assigned randomly by the ad network — this randomization is key. Because earlier ad exposure is exogenous, in-session variety is also exogenous, making the relationship between variety and CTR plausibly causal.

**Modeling approach:** Six models were trained across two model families (CART decision trees and XGBoost) and three feature scopes:
- **Within-session only** (`variety`, `rep`, `adimpsession`)
- **Pre-session only** (`ctruser`, `imptotal`, `varietytotal`, `adimptotal`)
- **Full feature set** (all variables)

CART models were constrained to a fixed number of leaf nodes to maintain interpretability. XGBoost models used regularized hyperparameters (`min_child_weight=5`, `gamma=5`) to prevent overfitting.

**Evaluation metrics:** AUC (discrimination) and Relative Information Gain (RIG), which measures log-loss improvement over a naive baseline of predicting the mean CTR for every impression.

## Results

### Signal value: pre-session vs. within-session

Pre-session history outperforms within-session signals by a wide margin across both models and both metrics.

| Model | AUC | RIG |
|---|---|---|
| CART – Within-session | 0.576 | 1.22% |
| CART – Pre-session | 0.638 | 3.48% |
| CART – Full | 0.644 | 3.92% |
| XGBoost – Within-session | 0.584 | 1.34% |
| XGBoost – Pre-session | 0.643 | 3.55% |
| **XGBoost – Full** | **0.666** | **5.08%** |

Within the pre-session feature set, the CART model uses only `ctruser` across all 7 splits — the other three pre-session variables add no measurable lift once a user's historical CTR is known. Within-session, the CART model relies entirely on `variety`, with `rep` and `adimpsession` pruned away. The full model CART incorporates both `ctruser` and `variety`, confirming these are the two dominant signals.

XGBoost consistently outperforms CART given the same feature set. Adding both signal types together (full model) provides the best performance.

![CTR by In-Session Ad Variety](outputs/ctr_by_variety.png)

### Effect of ad variety on CTR

The randomized in-session exposure makes this relationship interpretable as causal. CTR increases with each additional distinct ad seen, from roughly 9% at variety = 1 to 17% at variety = 6. The uptick flattens at variety = 7, though the confidence intervals for high-variety groups are wide and overlap — the apparent dip at 7 is not statistically significant.

### Business impact

The model-ranked top 5,000 impressions achieve an observed CTR of 19.5% versus 11.3% for the full test set. The model's predicted average CTR for this group (18.7%) is within 0.8 percentage points of actual — well-calibrated for deployment.

**ROI comparison (cost: $0.05/impression, value: $2.00/click):**

| Scenario | Impressions | Spend | Revenue | ROI |
|---|---|---|---|---|
| Buy all impressions | 21,095 | $1,055 | $4,752 | 351% |
| Buy top 5,000 | 5,000 | $250 | $1,954 | 682% |

![ROI by Impression Bin](outputs/marginal_roi_by_impression_bin.png)

### Budget allocation with competing channel

The marginal ROI of each successive batch of 500 impressions (ranked by predicted CTR) decays as lower-quality impressions are included. The competing price promotion channel offers a fixed ROI of 5.0. The crossover point falls between the 10th and 11th impression batch (impressions 5,001–5,500 yield ROI ~5.4 vs. ~4.4).

**Optimal allocation of a $1,000 budget:**
- Buy top 5,500 impressions → $275 in ad spend, $2,120 in revenue
- Remaining $725 → price promotions at ROI = 5
- **Blended ROI: 5.47**

## Conclusion

User behavioral history is the stronger targeting signal. A single feature — historical CTR — dominates the pre-session model, and pre-session variables collectively outperform within-session variables by roughly 2–3x on RIG. Within-session ad variety does have a real, causal, positive effect on click probability, but it contributes incrementally on top of what pre-session history already explains.

The business implication is straightforward: targeted impression buying with the full XGBoost model nearly doubles ROI, and marginal ROI analysis provides a principled framework for allocating a mixed marketing budget.

**Limitations:** The analysis covers a single campaign for one advertiser on one ad network. The causal interpretation of ad variety applies only within this experimental structure — the same inference would not hold in observational data. The XGBoost RIG of 5.1%, while best in class here, suggests substantial residual variance that likely reflects the inherent unpredictability of individual click behavior.

## Repository Structure

```
.
├── Firm_Decisions_Assignment_5.ipynb   # Full analysis notebook
├── variety_train.csv                   # Training data (~63K impressions)
├── variety_test.csv                    # Test data (~21K impressions)
├── outputs/                            # Generated charts
│   ├── ctr_by_variety.png
│   ├── model_performance_comparison.png
│   └── marginal_roi_by_impression_bin.png
└── README.md
```

## How to Run

1. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn xgboost`
2. Place `variety_train.csv` and `variety_test.csv` in the working directory
3. Run `Firm_Decisions_Assignment_5.ipynb` top to bottom
4. Run the visualization code below to regenerate charts in `outputs/`

---

## Visualization Code

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import xgboost as xgb
from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import roc_auc_score
import os

os.makedirs("outputs", exist_ok=True)

# ── Load and prepare data ──────────────────────────────────────────────────────
df_train = pd.read_csv("variety_train.csv")
df_test  = pd.read_csv("variety_test.csv")

imp_cost   = 0.05
click_gain = 2.0

# ── Retrain models and generate predictions ────────────────────────────────────
in_sess_vars  = ["variety", "rep", "adimpsession"]
pre_sess_vars = ["imptotal", "ctruser", "varietytotal", "adimptotal"]
full_vars     = [c for c in df_train.columns if c != "click"]

model_specs = {
    "withinsession_cart_pred": (
        DecisionTreeRegressor(max_leaf_nodes=5, random_state=42), in_sess_vars),
    "presession_cart_pred": (
        DecisionTreeRegressor(max_leaf_nodes=7, random_state=42), pre_sess_vars),
    "full_cart_pred": (
        DecisionTreeRegressor(max_leaf_nodes=7, random_state=42), full_vars),
    "withinsession_xgb_pred": (
        xgb.XGBClassifier(learning_rate=0.1, max_depth=6, n_estimators=100,
                           subsample=1, colsample_bytree=1, min_child_weight=5,
                           gamma=5, eval_metric="logloss"), in_sess_vars),
    "presession_xgb_pred": (
        xgb.XGBClassifier(learning_rate=0.1, max_depth=6, n_estimators=100,
                           subsample=1, colsample_bytree=1, min_child_weight=5,
                           gamma=5, eval_metric="logloss"), pre_sess_vars),
    "full_xgb_pred": (
        xgb.XGBClassifier(learning_rate=0.1, max_depth=4, n_estimators=100,
                           subsample=1, colsample_bytree=1, min_child_weight=5,
                           gamma=5, eval_metric="logloss"), full_vars),
}

for col, (model, feats) in model_specs.items():
    model.fit(df_train[feats], df_train["click"])
    if hasattr(model, "predict_proba"):
        df_test[col] = model.predict_proba(df_test[feats])[:, 1]
    else:
        df_test[col] = model.predict(df_test[feats])


# ── Chart 1: CTR by in-session variety ────────────────────────────────────────
fig, ax = plt.subplots(figsize=(8, 5))
sns.barplot(x="variety", y="click", data=df_train, ax=ax,
            color="#4C72B0", capsize=0.1, errwidth=1.5)
for p in ax.patches:
    ax.annotate(f"{p.get_height():.2f}",
                (p.get_x() + p.get_width() / 2, p.get_height()),
                ha="center", va="bottom", fontsize=9)
ax.set_xlabel("In-Session Ad Variety (distinct ads seen in slots 1–7)", fontsize=11)
ax.set_ylabel("Mean Click-Through Rate", fontsize=11)
ax.set_title("CTR Increases with In-Session Ad Variety", fontsize=13, fontweight="bold")
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda y, _: f"{y:.0%}"))
sns.despine()
plt.tight_layout()
plt.savefig("outputs/ctr_by_variety.png", dpi=300)
plt.show()


# ── Chart 2: Model performance — AUC and RIG side by side ─────────────────────
def rig(pred, actual):
    pred   = np.clip(np.array(pred), 1e-7, 1 - 1e-7)
    actual = np.array(actual)
    mu     = actual.mean()
    ll_m   = np.mean(-np.log(pred) * actual - np.log(1 - pred) * (1 - actual))
    ll_b   = np.mean(-np.log(mu)   * actual - np.log(1 - mu)   * (1 - actual))
    return (1 - ll_m / ll_b) * 100

pred_cols = list(model_specs.keys())
labels    = [
    "CART\nWithin-session", "CART\nPre-session", "CART\nFull",
    "XGB\nWithin-session",  "XGB\nPre-session",  "XGB\nFull",
]
aucs = [roc_auc_score(df_test["click"], df_test[c]) for c in pred_cols]
rigs = [rig(df_test[c], df_test["click"])           for c in pred_cols]

x     = np.arange(len(labels))
width = 0.38
colors_cart = ["#AEC6E8"] * 3
colors_xgb  = ["#4C72B0"] * 3
bar_colors  = colors_cart + colors_xgb

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))

bars1 = ax1.bar(x, aucs, color=bar_colors, edgecolor="white", linewidth=0.5)
ax1.set_xticks(x); ax1.set_xticklabels(labels, fontsize=9)
ax1.set_ylabel("AUC", fontsize=11)
ax1.set_title("AUC by Model", fontsize=12, fontweight="bold")
ax1.set_ylim(0.5, 0.70)
for bar, val in zip(bars1, aucs):
    ax1.text(bar.get_x() + bar.get_width() / 2, bar.get_height() + 0.002,
             f"{val:.3f}", ha="center", va="bottom", fontsize=8.5)
sns.despine(ax=ax1)

bars2 = ax2.bar(x, rigs, color=bar_colors, edgecolor="white", linewidth=0.5)
ax2.set_xticks(x); ax2.set_xticklabels(labels, fontsize=9)
ax2.set_ylabel("RIG (%)", fontsize=11)
ax2.set_title("Relative Information Gain by Model", fontsize=12, fontweight="bold")
ax2.set_ylim(0, 6.5)
for bar, val in zip(bars2, rigs):
    ax2.text(bar.get_x() + bar.get_width() / 2, bar.get_height() + 0.05,
             f"{val:.2f}%", ha="center", va="bottom", fontsize=8.5)
sns.despine(ax=ax2)

from matplotlib.patches import Patch
legend_elements = [Patch(facecolor="#AEC6E8", label="CART"),
                   Patch(facecolor="#4C72B0", label="XGBoost")]
fig.legend(handles=legend_elements, loc="lower center", ncol=2,
           fontsize=10, frameon=False, bbox_to_anchor=(0.5, -0.05))
fig.suptitle("Pre-session and full-feature models outperform within-session models",
             fontsize=13, fontweight="bold", y=1.01)
plt.tight_layout()
plt.savefig("outputs/model_performance_comparison.png", dpi=300, bbox_inches="tight")
plt.show()


# ── Chart 3: Marginal ROI by impression bin ────────────────────────────────────
df_ranked = df_test.sort_values("full_xgb_pred", ascending=False).reset_index(drop=True)
batch_size = 500
records    = []
for start in range(0, len(df_ranked), batch_size):
    subset = df_ranked.iloc[start : start + batch_size]
    spend  = imp_cost * len(subset)
    gain   = click_gain * subset["click"].sum()
    roi    = (gain - spend) / spend if spend > 0 else None
    records.append({
        "batch":      start // batch_size + 1,
        "rank_start": start + 1,
        "rank_end":   start + len(subset),
        "roi":        roi,
    })

roi_df = pd.DataFrame(records).dropna(subset=["roi"])

fig, ax = plt.subplots(figsize=(12, 5))
bar_colors_roi = [
    "#4C72B0" if r > 5 else ("#F28E2B" if r > 0 else "#E15759")
    for r in roi_df["roi"]
]
bars = ax.bar(roi_df["batch"], roi_df["roi"], color=bar_colors_roi, edgecolor="white")
ax.axhline(y=5, color="#E15759", linewidth=1.5, linestyle="--", label="Price promotion ROI = 5")
ax.set_xlabel("Impression Batch (ranked by predicted CTR, 500 per batch)", fontsize=11)
ax.set_ylabel("Marginal ROI", fontsize=11)
ax.set_title("Marginal ROI Decays as Lower-Quality Impressions Are Included",
             fontsize=13, fontweight="bold")
ax.set_xticks(roi_df["batch"][::2])
ax.xaxis.set_major_formatter(plt.FuncFormatter(
    lambda v, _: f"{int((v-1)*500+1):,}–{int(v*500):,}"))
plt.xticks(rotation=45, ha="right", fontsize=8)
ax.legend(fontsize=10)

from matplotlib.patches import Patch
legend_extra = [
    Patch(facecolor="#4C72B0", label="ROI > 5 (buy ads)"),
    Patch(facecolor="#F28E2B", label="0 < ROI ≤ 5 (favor promos)"),
    Patch(facecolor="#E15759", label="ROI ≤ 0"),
]
ax.legend(handles=legend_extra + [plt.Line2D([0], [0], color="#E15759",
          linewidth=1.5, linestyle="--", label="Promo ROI = 5")],
          fontsize=9, loc="upper right")
sns.despine()
plt.tight_layout()
plt.savefig("outputs/marginal_roi_by_impression_bin.png", dpi=300)
plt.show()
```

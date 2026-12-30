# Weis Wave Volume (WWV ZZ & WWV Sync) — Mathematical Design Specification

## 1. Overview
This document specifies the exact discrete-time mathematics used by both **Weis Wave Volume Zig Zag (`WWV ZZ`)** and **Weis Wave Volume Sync (`WWV Sync`)** in Pine Script v5.

Both indicators execute an identical **Renko-style brick-step state machine** and **cumulative wave accumulator** on every bar. Because the state transitions and reset rules are identical, every completed wave total plotted in `WWV Sync` matches the corresponding pivot label printed by `WWV ZZ`.

---

## 2. Indexing & Helper Operators
Let $t \in \{0, 1, 2, \dots\}$ denote the zero-based bar index (`bar_index`).

* Prior-bar value: $x_{t-1}$ corresponds to `x[1]`.
* Null-zero operator:
  $$\operatorname{nz}(x, a) = \begin{cases} a & \text{if } x = \text{na} \\ x & \text{otherwise} \end{cases}$$
  When $a$ is omitted, $a = 0$.

---

## 3. Input Parameters

| Parameter | Domain | Default | Description |
| :--- | :--- | :--- | :--- |
| `methodtype` | $\{\text{ATR}, \text{Traditional}, \text{Part of Price}\}$ | `ATR` | Brick/step sizing method |
| `methodvalue` ($m$) | $\mathbb{R}_{\ge 0}$ | $14.0$ | ATR length, fixed step, or price divisor |
| `pricesource` | $\{\text{Close}, \text{Open / Close}, \text{High / Low}\}$ | `Close` | Bar price source for brick checks |
| `useTrueRange` | $\{\text{Always}, \text{Auto}, \text{Never}\}$ | `Auto` | Volume vs. True Range weighting |
| `normalize` | $\{\text{true}, \text{false}\}$ | `false` | Divide cumulative volume by wave bar count |
| `isOscillating` | $\{\text{true}, \text{false}\}$ | `false` | Plot downwaves negative (`WWV Sync` only) |
| `maxSwings` | $\mathbb{Z} \in [10, 500]$ | $120$ | FIFO retention cap for lines/labels (`WWV ZZ`) |

---

## 4. Price Source Extraction
Define boolean flags:
$$\text{useClose} = (\text{pricesource} = \text{Close})$$
$$\text{useOpenClose} = (\text{pricesource} = \text{Open / Close}) \lor \text{useClose}$$

For each bar $t$:
$$op_t = \begin{cases} close_t & \text{if useClose} \\ open_t & \text{otherwise} \end{cases}$$

$$hi_t = \begin{cases} \max(close_t, op_t) & \text{if useOpenClose} \\ high_t & \text{otherwise} \end{cases}$$

$$lo_t = \begin{cases} \min(close_t, op_t) & \text{if useOpenClose} \\ low_t & \text{otherwise} \end{cases}$$

---

## 5. Step Size Calculation
The brick step size $s_t$ is computed as:

$$s_t = \begin{cases} \operatorname{ATR}(\operatorname{round}(m))_t & \text{if } \text{methodtype} = \text{ATR} \\ close_t / m & \text{if } \text{methodtype} = \text{Part of Price} \\ m & \text{if } \text{methodtype} = \text{Traditional} \end{cases}$$

Where $\operatorname{ATR}(N)_t$ is Wilder's smoothed Average True Range of length $N$, and True Range is:
$$\operatorname{TR}_t = \max\left(high_t - low_t,\; |high_t - close_{t-1}|,\; |low_t - close_{t-1}|\right)$$

---

## 6. Volume / Weight Base
For each bar $t$, the raw per-bar contribution $v_t$ is:

$$v_t = \begin{cases} \operatorname{TR}_t & \text{if } \text{useTrueRange} = \text{Always} \lor (\text{useTrueRange} = \text{Auto} \land volume_t = \text{na}) \\ \operatorname{nz}(volume_t, 0) & \text{otherwise} \end{cases}$$

---

## 7. Renko Brick-Step & Direction State Machine

### 7.1 Brick Reference & Bands
Let $c_{-1} = \text{na}$. For bar $t$:
$$p_t = \operatorname{nz}(c_{t-1}, 0)$$
$$\text{bandHi}_t = p_t + s_t, \qquad \text{bandLo}_t = p_t - s_t$$

The updated brick close $c_t$ is:
$$c_t = \begin{cases} hi_t & \text{if } hi_t > \text{bandHi}_t \\ lo_t & \text{if } lo_t < \text{bandLo}_t \\ p_t & \text{otherwise} \end{cases}$$

### 7.2 Wave Direction
Wave direction $d_t \in \{-1, 0, +1\}$:
$$d_t = \begin{cases} +1 & \text{if } c_t > p_t \\ -1 & \text{if } c_t < p_t \\ \operatorname{nz}(d_{t-1}, 0) & \text{otherwise} \end{cases}$$

### 7.3 Direction-Change Trigger
$$\Delta d_t = (d_t \neq d_{t-1}) \land (d_t \neq 0)$$

---

## 8. Wave Accumulation, Normalization & Reset Invariant
Both scripts maintain cumulative wave volume $V_t$ and bar count $n_t$ within the active leg.

### Case A — Direction Flip ($\Delta d_t = \text{true}$)
1. **Completed leg value** (using the pre-flip accumulators $V_{t-1}, n_{t-1}$):
   $$R^{\text{prev}}_t = \begin{cases} \dfrac{V_{t-1}}{n_{t-1}} & \text{if } \text{normalize} \land n_{t-1} > 0 \\[8pt] V_{t-1} & \text{otherwise} \end{cases}$$
2. **Completed leg direction** (opposite to the newly started wave $d_t$):
   $$d^{\text{comp}}_t = -d_t$$
3. **Reset accumulators for the new wave** (seeded with the flip bar $t$):
   $$V_t = v_t, \qquad n_t = 1$$

### Case B — Continuation ($\Delta d_t = \text{false}$)
$$V_t = V_{t-1} + v_t, \qquad n_t = n_{t-1} + 1$$

---

## 9. Lower-Pane Output Equations (`WWV Sync`)

### 9.1 Completed Wave Column (plotted when $\Delta d_t = \text{true}$)
$$y^{\text{comp}}_t = \begin{cases} -R^{\text{prev}}_t & \text{if } \text{isOscillating} \land d^{\text{comp}}_t < 0 \\ +R^{\text{prev}}_t & \text{otherwise} \end{cases}$$

* If $d^{\text{comp}}_t = +1$: plotted in `teal` (Completed Up Wave).
* If $d^{\text{comp}}_t = -1$: plotted in `maroon` (Completed Down Wave).

### 9.2 Active Wave Histogram (optional live preview)
$$R^{\text{live}}_t = \begin{cases} \dfrac{V_t}{n_t} & \text{if } \text{normalize} \land n_t > 0 \\[8pt] V_t & \text{otherwise} \end{cases}$$

$$y^{\text{live}}_t = \begin{cases} -R^{\text{live}}_t & \text{if } \text{isOscillating} \land d_t < 0 \\ +R^{\text{live}}_t & \text{otherwise} \end{cases}$$

---

## 10. Price-Chart Overlay Geometry (`WWV ZZ`)

### 10.1 Intra-Wave Extreme Tracking
Maintain active leg extreme $(E_t, b_t)$ where $E_t$ is the extreme price and $b_t$ is its bar index:

* If $d_t > 0$ and $high_t \ge E_{t-1}$: $(E_t, b_t) = (high_t, t)$.
* If $d_t < 0$ and $low_t \le E_{t-1}$: $(E_t, b_t) = (low_t, t)$.
* Otherwise: $(E_t, b_t) = (E_{t-1}, b_{t-1})$.

### 10.2 Segment & Label Updates on Flip ($\Delta d_t = \text{true}$)
1. Place a label at $(b_{t-1}, E_{t-1})$ displaying formatted $R^{\text{prev}}_t$:
   * If $d_t > 0$ (prior leg was down): label `▼ R_prev` below pivot (`maroon`).
   * If $d_t < 0$ (prior leg was up): label `▲ R_prev` above pivot (`teal`).
2. Start a new line segment from $(b_{t-1}, E_{t-1})$ to $(t, close_t)$, updating its second endpoint to $(b_t, E_t)$ on subsequent bars.
3. Enforce FIFO history cap: if $|\text{lines}| > \text{maxSwings}$ or $|\text{labels}| > \text{maxSwings}$, delete the oldest object.

### 10.3 Volume Formatting
$$f(v) = \begin{cases} \text{round}_2(v / 10^7) + \text{"Cr"} & \text{if } v \ge 10^7 \\ \text{round}_2(v / 10^5) + \text{"L"} & \text{if } 10^5 \le v < 10^7 \\ \text{round}_1(v / 10^3) + \text{"K"} & \text{if } 10^3 \le v < 10^5 \\ \text{round}_2(v) & \text{otherwise} \end{cases}$$

---

## 11. Known Edge Cases
1. **Real-time intra-bar updates:** Before bar close, $c_t$, $d_t$, and $(E_t, b_t)$ can update live; completed legs remain anchored once confirmed on bar close.
2. **Initial bar ($t = 0$):** Because $p_0 = \operatorname{nz}(c_{-1}, 0) = 0$, the first bar typically sets $c_0 = hi_0$ when price is positive, initializing $d_0 = +1$.
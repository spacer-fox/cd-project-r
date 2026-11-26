# Project guide: CD PROJEKT returns, ARIMAX and GARCH

*Przewodnik do projektu: what each step does, why, how to read the results and how to
code it in R. Written in English, with the Polish terms in **bold** so you can say them
in class. Every section ends with a ready sentence in Polish ("**Po polsku:**").*

The code below uses the same object names as `P1_Hilger_Sujdak_Milc_v2.Rmd`, so you can
point to the matching chunk in the report.

---

## 0. The project in 60 seconds

- **What we model:** daily log returns of CD PROJEKT shares (GPW), 2020-01-03 to
  2025-12-30, 1501 days.
- **Explanatory variables (zmienne objaśniające):** the USD/PLN exchange rate, the WIG index
  (the whole Warsaw market) and a 0/1 variable for 8 important company events.
- **Models:** ARIMAX for the expected return (the "mean"), then GARCH for the risk (the
  "variance"), with a Student-t distribution for fat tails.
- **Test:** we forecast December 2025 (19 days) one day ahead and compare with a naive
  forecast.

**Main findings:**

1. **The market (WIG) is the main driver.** Beta ≈ 0.86–0.95: when WIG moves 1%,
   CD PROJEKT moves about 0.9%.
2. **Without WIG the model gets USD/PLN wrong.** USD/PLN alone gives −0.31. With WIG it
   becomes +0.30, so a weaker złoty helps the company (it earns mostly in foreign
   currencies). The effect was strong in 2020–2021 and is about zero in 2022–2025.
3. **COVID had two sides.** In the crash the stock fell with the market (−19.8% vs −32.4%
   for WIG). Over the whole shock period (20.02–30.06.2020) it gained +19.4% while WIG
   lost 14.5%, most likely thanks to the gaming boom.
4. **Events** (game delays, releases) lower the return by about 3 percentage points
   beyond what the market explains, and raise volatility.
5. **Returns are not predictable, risk is.** No autocorrelation in returns, a strong
   ARCH effect in volatility. The model forecasts risk well but cannot forecast
   direction in advance.

**Po polsku:** *„Modelujemy dzienne logarytmiczne stopy zwrotu CD PROJEKT. Najważniejszym
czynnikiem jest rynek, a po jego uwzględnieniu słabszy złoty okazuje się dla spółki
korzystny. Stopy zwrotu są nieprzewidywalne, ale ich zmienność da się modelować
modelem GARCH.”*

---

## 1. Data and log returns (stopy zwrotu logarytmiczne)

**What:** the return from yesterday's close to today's close:

```
r_t = ln(P_t / P_(t-1))
```

**Why log returns and not prices?**

- Prices have a trend and are **non-stationary** (see section 4); returns are not.
- A log return ≈ percentage change for small moves (0.02 ≈ 2%).
- Log returns **add up** over time: the sum over a period = the total log return for
  that period. That's how we compute the COVID cumulative returns.

**Important detail:** join the three series (CDR, USD/PLN, WIG) on common dates
**first**, then compute returns. Forex trades on days the GPW is closed (e.g. 6 January).
If you compute USD returns first, on those days the stock return covers 2 days and the
USD return only 1.

```r
dane_model <- read.csv("cdr_d.csv") |>
  mutate(Data = as.Date(Data)) |>
  inner_join(wczytaj("usdpln_d.csv", "usd_zamkniecie"), by = "Data") |>
  inner_join(wczytaj("wig_d.csv", "wig_zamkniecie"), by = "Data") |>
  arrange(Data) |>
  mutate(lsz     = log(Zamkniecie / lag(Zamkniecie)),        # CD PROJEKT
         usd_lsz = log(usd_zamkniecie / lag(usd_zamkniecie)),  # USD/PLN
         wig_lsz = log(wig_zamkniecie / lag(wig_zamkniecie))) |>  # WIG
  slice(-1)   # the first row has no previous day
```

**Po polsku:** *„Pracujemy na logarytmicznych stopach zwrotu, bo ceny są niestacjonarne.
Najpierw łączymy szeregi po wspólnych datach, a dopiero potem liczymy stopy zwrotu.”*

---

## 2. Descriptive statistics (statystyki opisowe)

| Measure | Polish | What it tells you | Our value |
|---|---|---|---|
| mean | **średnia** | average daily return | ≈ 0 |
| standard deviation | **odchylenie standardowe** | typical size of a daily move = risk | 2.91% |
| skewness | **skośność** | asymmetry; < 0 = big drops more common than big rises | −0.30 (**lewostronna**) |
| kurtosis | **kurtoza** | how fat the tails are; normal = 3 | 6.91 (excess 3.91) |

- **Fat tails (grube ogony):** extreme days happen much more often than a normal
  distribution predicts. That's why we later use the **t-Student** distribution.
- `moments::kurtosis()` gives the **raw** kurtosis (normal = 3). Excess kurtosis = raw − 3.
- **QQ plot (wykres kwantyl-kwantyl):** if the points lie on the red line, the data are
  normal. Ours bend away at both ends = fat tails.

```r
sd(dane$lsz); summary(dane$lsz)
moments::skewness(dane$lsz)
moments::kurtosis(dane$lsz)          # raw kurtosis, normal = 3
qqnorm(dane$lsz); qqline(dane$lsz, col = "red")
```

**Po polsku:** *„Rozkład stóp zwrotu jest leptokurtyczny, ma grube ogony i lekką asymetrię
lewostronną, więc nie jest normalny.”*

---

## 3. Autocorrelation (autokorelacja)

**Question:** does today's return depend on previous days' returns? If yes, we could
predict it.

- **ACF (funkcja autokorelacji):** correlation between `r_t` and `r_(t-k)` for each lag
  k. Bars outside the blue band = significant.
- **PACF (cząstkowa autokorelacja):** the same, but with the effect of the lags in
  between removed.
- ACF suggests the **MA order q**, PACF suggests the **AR order p**.

**Tests:**

| Test | H0 | R |
|---|---|---|
| Box-Pierce | no autocorrelation | `Box.test(x)`: **only lag 1!** |
| Ljung-Box | no autocorrelation up to lag m | `Box.test(x, lag = 10, type = "Ljung-Box")` |

- p-value > 0.05 → **do not reject H0** → no autocorrelation.
- "No autocorrelation" ≠ "independent". Returns can be uncorrelated while their
  **squares** are correlated (volatility clustering, section 8).
- **For model residuals**, subtract the number of ARMA parameters: `fitdf = p + q`
  (`checkresiduals()` does this automatically).

**Our result:** Ljung-Box p = 0.66 (10 lags) and 0.22 (20 lags). Only lags 13–14 slightly
cross the band, which at 15 lags is what chance alone produces. So p = 0, q = 0.

```r
Box.test(dane$lsz, lag = 10, type = "Ljung-Box")
acf(dane$lsz)
pacf(dane$lsz, lag.max = 15)
```

**Po polsku:** *„Test Ljunga-Boxa nie daje podstaw do odrzucenia hipotezy o braku
autokorelacji, więc stopy zwrotu nie są skorelowane liniowo.”*

---

## 4. Stationarity: ADF test (stacjonarność, test ADF)

**Stationary (stacjonarny)** = mean and variance don't change over time. ARMA models need
stationary data.

**ADF (Augmented Dickey-Fuller) test:**

- **H0: unit root (pierwiastek jednostkowy)** = non-stationary.
- H1: stationary.
- **Left-tailed (lewostronny):** reject H0 when the test statistic is **more negative**
  than the critical value.
- **Don't use the p-values in the regression table.** Under H0 the statistic follows the
  Dickey-Fuller distribution, not t. Compare with the critical values (`5pct`).

**Variants (`type`):**

| `type` | Includes | Use for |
|---|---|---|
| `"none"` | nothing | series with mean 0 and no drift |
| `"drift"` | intercept (**wyraz wolny**) | returns |
| `"trend"` | intercept + trend | prices (they drift) |

**Our result:**

- log prices: τ3 = −1.19 > −3.41 → unit root → **non-stationary**;
- returns: τ2 = −27.93 < −2.86 → **stationary**.

So prices are **I(1)** (zintegrowane w stopniu pierwszym): differencing them once (=
returns) makes them stationary. That's why d = 0 when we model returns.

```r
library(urca)
adf_poziom <- ur.df(log(dane$Zamkniecie), type = "trend", selectlags = "AIC")
adf_stopy  <- ur.df(dane$lsz,            type = "drift", selectlags = "AIC")
summary(adf_poziom)   # compare "Value of test-statistic" with "5pct"
```

**Po polsku:** *„Statystyka ADF dla cen jest większa od wartości krytycznej, więc nie
odrzucamy hipotezy o pierwiastku jednostkowym. Dla stóp zwrotu jest mniejsza, więc są
stacjonarne. Ceny są I(1).”*

---

## 5. Explanatory variables and the "missing market" problem

### Variables

- `usd_lsz`: daily return of USD/PLN. Positive = the złoty weakened.
- `wig_lsz`: daily return of WIG (whole market). We use WIG, not WIG-GAMES, because
  CD PROJEKT is a big part of WIG-GAMES (we'd be comparing the stock with itself).
- `wydarzenia`: **dummy variable (zmienna binarna)**, 1 on the **first trading session
  when the market could react** to the news. If news came after the close, that's the
  next day. 8 days in total.

### Omitted variable bias (obciążenie z powodu pominiętej zmiennej)

If a model leaves out a variable that (a) affects y and (b) is correlated with an
included variable, the included variable "steals" its effect.

- USD/PLN and WIG are correlated (−0.32): when the dollar strengthens, the Warsaw market
  usually falls.
- USD/PLN alone: **−0.31**, which looks like "a weak złoty hurts the company".
- USD/PLN + WIG: **+0.30**, so a weak złoty actually **helps**, for the same market move.
  The first result was the market hiding inside USD/PLN.

### Robust standard errors (odporne błędy standardowe, HC1)

Normal standard errors assume constant variance. Our returns have changing variance
(ARCH), so we use **heteroskedasticity-robust** errors: `vcovHC(m, type = "HC1")`.

```r
library(lmtest); library(sandwich)
m <- lm(lsz ~ usd_lsz + wig_lsz, data = dane_model)
coeftest(m, vcov = vcovHC(m, type = "HC1"))
```

**Po polsku:** *„Bez indeksu WIG współczynnik przy kursie USD/PLN jest ujemny, bo kurs
przejmuje część ruchów rynku. Po dodaniu WIG zmienia znak na dodatni: słabszy złoty
pomaga spółce.”*

---

## 6. Periods and COVID (okresy i COVID)

We run the same regression separately in 4 periods:

| Period | USD/PLN effect | p-value |
|---|---|---|
| before COVID (to 19.02.2020) | too few days (33) | — |
| COVID shock (20.02–30.06.2020) | +0.57 | 0.047 |
| rest of 2020–2021 | +0.91 | 0.007 |
| 2022–2025 | +0.07 | 0.53 |

- The currency mattered in 2020–2021 and has had almost no effect since 2022.
- Market beta is high everywhere (0.83–1.12).
- One coefficient for 2020–2025 **averages over different regimes**, which matches the
  Nyblom result in section 9.

**COVID had two sides:**

| | CD PROJEKT | WIG |
|---|---|---|
| crash 20.02–23.03.2020 | −19.8% | −32.4% |
| whole shock 20.02–30.06.2020 | **+19.4%** | **−14.5%** |

- **"The economy":** day to day the stock still followed the market (beta 1.08 in the
  shock, like other periods).
- **"The gaming boom":** on top of that, a strong upward drift of about 34 percentage
  points above the index. The expected Cyberpunk 2077 release probably helped too.

```r
# cumulative return over a period = exp(sum of log returns) - 1
dane_model |>
  filter(Data >= as.Date("2020-02-20"), Data <= as.Date("2020-06-30")) |>
  summarise(cdr = exp(sum(lsz)) - 1, wig = exp(sum(wig_lsz)) - 1)
```

**Po polsku:** *„COVID działał w dwie strony: w czasie krachu spółka spadała z rynkiem, ale
w całym okresie szoku wyprzedziła WIG o około 34 punkty procentowe dzięki boomowi na
gry.”*

---

## 7. ARIMA and ARIMAX

### What the letters mean

**ARIMA(p, d, q):**

- **p: AR (autoregresja)** = how many past **values** of y matter;
- **d: differencing (różnicowanie)** = how many times we difference to get stationarity
  (returns are already differenced, so d = 0);
- **q: MA (średnia ruchoma)** = how many past **shocks** (errors) matter.

**ARIMAX** = ARIMA + explanatory variables (X). In `forecast::Arima()` it's "regression
with ARIMA errors": `y = β·X + error`, where the error follows an ARIMA process.

### Choosing the order: information criteria (kryteria informacyjne)

- **AIC, AICc, BIC:** fit quality with a penalty for the number of parameters. **Lower
  = better.**
- **AICc:** AIC corrected for small samples.
- **BIC:** penalises extra parameters more, so it prefers simpler models.
- `auto.arima()` tries many (p, q) and picks the lowest AICc.

### Our result

- **With WIG:** `auto.arima()` picks **ARIMA(0,0,0)**, i.e. no AR or MA terms. Residuals
  have no autocorrelation (p = 0.69).
- **Without WIG:** it picks ARIMA(2,0,3), but ar2 = −0.951 and ma2 = +0.960 almost cancel.

### Root cancellation (znoszenie się pierwiastków)

- An ARMA model has AR roots and MA roots. If an AR root ≈ an MA root, they **cancel**
  and the model is really a simpler one in disguise.
- Then many parameter combinations describe the same process → **unidentifiable (źle
  identyfikowalny)**. Estimates are unstable (different on another computer), and the
  "very significant" parameters mean nothing.

### Stationarity and invertibility (stacjonarność i odwracalność)

- **Inverse roots inside the unit circle:** AR part stationary, MA part invertible.
- A modulus close to 1 = close to the boundary.
- `plot(model)` draws them.

```r
library(forecast); library(lmtest)
xreg_train <- as.matrix(dane_train[, c("usd_lsz", "wig_lsz", "wydarzenia")])

model_arimax <- auto.arima(dane_train$lsz, d = 0, xreg = xreg_train,
                           ic = "aicc", stepwise = FALSE, approximation = FALSE)
coeftest(model_arimax)        # z-tests: |z| > 1.96 → significant at 5%
checkresiduals(model_arimax)  # Ljung-Box on residuals (fitdf done for you)

model_202 <- Arima(dane_train$lsz, order = c(2, 0, 2), xreg = xreg_bez_wig)
plot(model_202)               # inverse AR and MA roots
```

**Po polsku:** *„Po uwzględnieniu rynku auto.arima wybiera model ARIMA(0,0,0). Bez rynku
wybiera ARIMA(2,0,3), ale pierwiastki AR i MA się znoszą, więc ta dynamika jest pozorna.”*

---

## 8. Heteroskedasticity (heteroskedastyczność) and the residual distribution

**Heteroskedasticity** = the variance of errors changes over time.

**Volatility clustering (skupianie zmienności):** big moves follow big moves, calm days
follow calm days. You see it in the returns plot and in the ACF of **squared**
residuals.

| Test | H0 | R | Our result |
|---|---|---|---|
| ARCH-LM (Engle) | no ARCH effect = constant variance | `FinTS::ArchTest(res, lags = 5)` | p < 0.001 → ARCH effect |
| Jarque-Bera | residuals are normal | `tseries::jarque.bera.test(res)` | p < 0.001 → not normal |

What this means:

- **ARCH effect** → we need a model for the variance (**GARCH**).
- **Not normal** → use the **t-Student** distribution. Otherwise the model underestimates
  the risk of extreme days.
- The ARIMAX p-values assume constant variance, so with an ARCH effect they are **too
  optimistic**. The GARCH model gives the reliable ones.

```r
reszty <- residuals(model_arimax)
acf(reszty^2)                       # squared residuals
FinTS::ArchTest(reszty, lags = 5)
tseries::jarque.bera.test(reszty)
```

**Po polsku:** *„Test ARCH-LM odrzuca hipotezę o stałej wariancji, a test Jarque-Bera
odrzuca normalność reszt. Dlatego stosujemy model GARCH z rozkładem t-Studenta.”*

---

## 9. GARCH (the risk model)

### The idea in one picture

Split the error into **size** × **random shock**:

```
error_t = sqrt(h_t) * z_t
```

- **h_t = conditional variance (wariancja warunkowa):** how risky day t is expected to
  be.
- **z_t:** a standardised shock (mean 0, variance 1), here from a t-distribution.

**GARCH(1,1) equation (równanie wariancji):**

```
h_t = omega + alpha * error_(t-1)^2 + beta * h_(t-1) + gamma * event_t
```

| Parameter | Meaning | Our value |
|---|---|---|
| omega | base level of variance | small, significant |
| **alpha1** | reaction to **yesterday's shock** ("news") | 0.215 |
| **beta1** | **memory** of yesterday's risk level | 0.614 |
| alpha1 + beta1 | **persistence (trwałość)**: < 1 = variance is stationary | 0.829 |
| half-life | days until a volatility shock halves = ln(0.5) / ln(α+β) | ≈ 3.7 days |
| vxreg1 (gamma) | events in the variance equation ("GARCHX") | > 0, p = 0.037 |
| shape | **degrees of freedom (stopnie swobody)** of the t-distribution | 4.02 |

- Our persistence (0.83) is **moderate**; daily stock returns usually show 0.95–0.99.
- **shape:** the lower it is, the fatter the tails. Kurtosis is finite only when shape
  > 4, so 4.02 is right at the edge.

### The mean equation (równanie średniej)

- **ARMA(0,0)** plus our 3 regressors: `mxreg1` = USD/PLN, `mxreg2` = WIG,
  `mxreg3` = events.
- **Our result:**
  - WIG 0.86 (p < 0.001);
  - USD/PLN +0.13 (p = 0.098, not significant at 5%);
  - events −3.1 percentage points (p = 0.018).

### Robust standard errors in `rugarch`

Use the **"Robust Standard Errors"** table. The variance is already modelled by GARCH;
robust errors protect against the chosen distribution (t) not being exactly right.

### Reading the diagnostics in `show(fit)`

| Test in the output | H0 | Good result | Ours |
|---|---|---|---|
| Weighted Ljung-Box, standardised residuals | no autocorrelation | p > 0.05 | ✓ |
| Weighted Ljung-Box, **squared** standardised residuals | no autocorrelation in squares | p > 0.05 | ✓ |
| Weighted ARCH LM | no remaining ARCH | p > 0.05 | ✓ |
| **Nyblom stability** | parameters **constant over time** | statistic < critical value | ✗ 4.23 > 2.82 |
| Sign Bias | no asymmetry (good vs bad news) | p > 0.05 | ✓, so plain sGARCH is enough |
| Adjusted Pearson goodness-of-fit | the distribution fits | p > 0.05 | ✓ |

**Nyblom failing** = the variance parameters (omega, alpha1, beta1, shape) changed over
2020–2025. That's the same message as section 6: different regimes (COVID, after
Cyberpunk, calm 2024–2025).

```r
library(rugarch)
spec_garch <- ugarchspec(
  mean.model     = list(armaOrder = c(0, 0), include.mean = TRUE,
                        external.regressors = xreg_train),
  variance.model = list(model = "sGARCH", garchOrder = c(1, 1),
                        external.regressors = as.matrix(dane_train$wydarzenia)),
  distribution.model = "std"      # Student-t; "norm" = normal, "sstd" = skewed t
)
fit_garch <- ugarchfit(spec = spec_garch, data = dane_train$lsz, solver = "hybrid")
show(fit_garch)
persistence(fit_garch); halflife(fit_garch)
fit_garch@fit$robust.matcoef      # the robust table
```

**Po polsku:** *„Alpha mierzy reakcję wariancji na wczorajszy szok, beta pamięć poziomu
ryzyka. Ich suma 0,83 jest mniejsza od 1, więc proces wariancji jest stacjonarny. Test
Nybloma pokazuje jednak, że parametry nie są stabilne w czasie.”*

---

## 10. Forecasting (prognoza krocząca)

### How it works

- **Rolling forecast (prognoza krocząca):** for each day of December 2025, forecast 1 day
  ahead (`n.ahead = 1`).
- **Refit:** re-estimate the parameters every 5 days (`refit.every = 5`) on an
  **expanding window (okno rozszerzające się)** (`refit.window = "recursive"`). Use
  `"moving"` for a fixed-length window.

### Error measures (miary błędu prognozy)

| Measure | Formula / meaning | Model | Naive (0) |
|---|---|---|---|
| RMSE | sqrt(mean(error²)); punishes big errors | 2.12% | 2.28% |
| MAE | mean(abs(error)) | 1.59% | 1.69% |
| MDA | % of days with the right direction (up/down) | 13 of 19 | — |
| Coverage of the 95% interval | % of days inside the band | 18 of 19 | — |

- **Naive forecast (prognoza naiwna):** "tomorrow's return = 0". Always compare with it;
  RMSE alone means nothing.
- **Is MDA better than a coin toss?** Binomial test: `binom.test(13, 19, p = 0.5)` gives
  p = 0.084, so no, not significantly.
- **The 95% interval uses the t quantile** (`qdist("std", 0.975, shape = ...)`), not
  1.96, because the model assumes a t-distribution.

### ⚠️ Conditional vs ex ante (warunkowa vs ex ante): the key caveat

- The model uses **same-day** WIG and USD/PLN, which are **not known** when you'd make
  the forecast (end of day t−1). So the mean forecast is **conditional**: "what would
  CDR do *if* the market moved like it did".
- Yesterday's WIG and USD/PLN are not significant (p = 0.13 and 0.65), so **ex ante the
  model can't predict direction**.
- **The risk forecast is genuinely ex ante:** h_t depends only on the past. An interval
  centred at 0 with the GARCH width covered 18 of 19 days.

```r
roll_fit <- ugarchroll(spec_roll, data = dane_model$lsz, n.ahead = 1,
                       forecast.length = nrow(dane_test),
                       refit.every = 5, refit.window = "recursive", solver = "hybrid")
df_forecast <- as.data.frame(roll_fit)     # columns Mu, Sigma, Shape, Realized
rmse   <- sqrt(mean((df_forecast$Realized - df_forecast$Mu)^2))
rmse_0 <- sqrt(mean(df_forecast$Realized^2))   # naive forecast = 0
```

**Po polsku:** *„Prognoza średniej jest warunkowa, bo korzysta z zachowania rynku z tego
samego dnia. Ex ante model nie przewiduje kierunku zmian, ale dobrze prognozuje
zmienność.”*

---

## 11. Cheat sheet: all tests on one page (ściąga)

| Test | Checks | H0 | Decision | R function |
|---|---|---|---|---|
| Ljung-Box | autocorrelation | none | p > 0.05 → OK | `Box.test(x, lag, type = "Ljung-Box", fitdf)` |
| ADF | stationarity | unit root | stat < critical → stationary | `urca::ur.df()` |
| ARCH-LM | changing variance | no ARCH | p < 0.05 → need GARCH | `FinTS::ArchTest()` |
| Jarque-Bera | normality | normal | p < 0.05 → use t | `tseries::jarque.bera.test()` |
| z / t test on a coefficient | is it ≠ 0? | coefficient = 0 | p < 0.05 → significant | `lmtest::coeftest()` |
| Nyblom | parameter stability | stable | stat > critical → unstable | in `show(fit)`, `nyblom()` |
| Sign bias | asymmetry | none | p > 0.05 → sGARCH OK | in `show(fit)`, `signbias()` |
| Pearson GoF | distribution fit | fits | p > 0.05 → OK | in `show(fit)`, `gof()` |
| Binomial | MDA > 50%? | p = 0.5 | p < 0.05 → better than chance | `binom.test()` |

**Rule of thumb:** p-value < 0.05 → reject H0 (**odrzucamy H0**); p-value > 0.05 → no
grounds to reject H0 (**nie ma podstaw do odrzucenia H0**). Never say "we accept H0".

---

## 12. Questions you may get, with short answers (możliwe pytania)

**Why log returns and not prices?**
Prices are non-stationary (ADF), returns are stationary. Log returns also add up over
time.

**Why d = 0?**
We already model returns, which are differenced log prices. Differencing again would be
over-differencing.

**Why did `auto.arima` choose (2,0,3) without WIG but (0,0,0) with it?**
Without WIG the AR and MA roots cancel, so the dynamics are fake. Once the market
explains a large part of the variance, those patterns stop improving the fit.

**Why GARCH?**
The ARCH-LM test shows changing variance (volatility clustering). ARIMA assumes constant
variance.

**Why the t-distribution?**
Jarque-Bera rejects normality and kurtosis is 6.9 (normal = 3). With a normal
distribution, risk would be underestimated.

**What do alpha and beta mean?**
Alpha = reaction to yesterday's shock. Beta = memory of yesterday's risk. Alpha + beta
< 1 = stationary variance.

**Why did the USD/PLN coefficient change sign?**
Omitted variable bias. USD/PLN is correlated with WIG (−0.32), so without WIG it picked
up the market's movement.

**Is the event effect reliable?**
Only partly: it's based on 8 days that mix bad news (delays) and good news (releases).
It's an average reaction to an "important day".

**Can the model predict the share price?**
Not its direction in advance. It describes how the stock depends on the market and the
currency, and it forecasts risk.

**What's the main weakness?**
The parameters are unstable over time (Nyblom), the test period is short (19 days), and
the mean forecast uses same-day market data.

**What would you do next?**
Separate models per period (or a moving window), split the event variable, a longer test
period with VaR backtests (Kupiec, Christoffersen), and the skewed t-distribution.

---

## 13. Glossary: English → Polish (słowniczek)

| English | Polish |
|---|---|
| log return | logarytmiczna stopa zwrotu |
| explanatory variable / regressor | zmienna objaśniająca / regresor |
| dummy variable | zmienna binarna (zero-jedynkowa) |
| standard deviation | odchylenie standardowe |
| skewness / kurtosis | skośność / kurtoza |
| fat tails | grube ogony |
| autocorrelation / partial autocorrelation | autokorelacja / autokorelacja cząstkowa |
| lag | opóźnienie |
| stationary / unit root | stacjonarny / pierwiastek jednostkowy |
| critical value | wartość krytyczna |
| intercept / trend | wyraz wolny / trend |
| differencing / integrated of order 1 | różnicowanie / zintegrowany w stopniu pierwszym |
| information criterion | kryterium informacyjne |
| residuals | reszty |
| invertible | odwracalny |
| unit circle | koło jednostkowe |
| omitted variable bias | obciążenie z powodu pominiętej zmiennej |
| robust standard errors | odporne błędy standardowe |
| heteroskedasticity | heteroskedastyczność |
| volatility clustering | skupianie zmienności |
| conditional variance | wariancja warunkowa |
| persistence / half-life | trwałość / okres połowicznego wygasania |
| degrees of freedom | stopnie swobody |
| parameter stability | stabilność parametrów |
| rolling forecast / expanding window | prognoza krocząca / okno rozszerzające się |
| naive forecast / benchmark | prognoza naiwna / punkt odniesienia |
| coverage of the interval | pokrycie przedziału |
| reject / fail to reject H0 | odrzucamy H0 / nie ma podstaw do odrzucenia H0 |

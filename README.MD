# Pyramid of Habitability: Geometry of the Habitable Corridor

**Part II of the Structure/Data project.** This repository contains the
reproducible companion to the working document
`docs/pyramid_of_habitability_v2.md`: a two-stage Monte Carlo pipeline
(nb22–nb28) mapping the parameter space (α, m_q, δ_D, ε) onto the floors of
the "pyramid of habitability" (fermion floor → chemistry floor → Hoyle-state
floor → oxygen-band floor), a robustness geometry suite (Tests 0–9), the
N-01 twin-prime analyzer (nb31, phases 1–2), the pre-registered oxygen
prediction (nb30), and the external cross-check against published refits of
the Hoyle-state slope (∂ε_H/∂M_π = +0.078 from the coefficient identity
215/287).

> **Predecessor.** This work is a direct continuation of:
> S. A. Inozemtsev, *"Structure and Data: QCA as a Framework for Separating
> Emergent Structure and Contingent Parameters in Particle Physics"*,
> Version 14.4 (Final), November 11, 2026 — currently under review.
> <!-- TODO: insert DOI / arXiv ID here upon acceptance -->
> The framework paper establishes the structure/data classification
> methodology (8 + 4 + 5 + 4 sectors) and deliberately makes **no** new
> physical predictions; the present repository applies that methodology and
> yields the first quantitative predictions.

## Status

- First paper (methodology): **under review** (v14.4, November 11, 2026).
- This part: **private repository**; public release (Zenodo DOI) is planned
  only after the first paper's refereeing is complete, to keep the correct
  order: method first, predictions second.
- The letter containing both predictions (∂ε_H/∂M_π = +0.078,
  Q_q(ε_H) ≈ +5 MeV; Q_em^O/|Q_q^O| ≈ 1.498 for the 7.1187 MeV 0+ state in
  ¹⁶O) is **not included** in this repository; it is cited in the document
  as a private communication (November 2026).
- **Correspondence moratorium** (since 2026-12-20): no follow-up letters
  until stable external data are available (document §9, §11.4).

## Chronology of fixation

| Date | Event |
|---|---|
| 2026-11-11 | First paper v14.4 (Final) submitted to review |
| 2026-11-19 | nb30: pre-registration of prediction №2 (external-data slots **empty**; stamps in `RESULTS_NB30.json`) |
| 2026-11-19 | nb31 phase 1: honest zero result (stamps in `RESULTS_NB31.json`) |
| 2026-11    | Letter with both predictions sent to the NLEFT group (private communication; the date is preserved in the mailbox — independent timestamp) |
| 2026-12-20 | v2.0: unified notebook (72 cells, run-all clean), protocol corrections №16–18 |

All v1.0 files are archived unchanged in `legacy/` (deliberately excluded
from the repository).

## Repository layout

    pyramid-of-habitability/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE                 (code & notebooks: MIT)
    ├── LICENSE-DOCS.md         (document & figures: CC BY 4.0)
    ├── .gitignore
    ├── docs/
    │   ├── pyramid_of_habitability_v2.md — the working document, v2.0
    │   └── PROJECT_STATUS.md             — status, protocol, honest failures
    ├── notebooks/
    │   └── pyramid_unified_v2_0_full.ipynb — unified notebook v2.0:
    │       pipeline nb22–nb28 + robustness v1/v2 + nb30 + nb31 +
    │       error-budget reconstruction (72 cells; Run all ≈ 15 s)
    ├── visualization/
    │   └── generate_fig.ipynb           — all six figures; NOT part of the
    │                                      pipeline; traces every figure to its
    │                                      source cell
    ├── figures/
    │   ├── fig01_corridor.png
    │   ├── fig02_floors.png
    │   ├── fig03_boundary_curvature.png
    │   ├── fig04_width_hierarchy.png
    │   ├── fig05_pc1_angle.png
    │   └── fig06_external_check.png
    ├── RESULTS_NB30.json                — pre-registration stamps (2026-11-19)
    └── RESULTS_NB31.json                — phase-1 zero-result stamp

## Reproduction

Any environment with Python ≥ 3.10 works (Google Colab is fine).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_unified_v2_0_full.ipynb   # Run All

A clean end-to-end run (36 code cells, ≈ 15 s) must pass all assertions,
including: fermion floor 0.9029 / 0.6690 / 0.2844; chemistry floor 0.6361,
carbon 0.00760; habitable volume ≈ 1.2·10⁻³ (H = ±1); axis angles
36.8379° / 56.2792°; PC1 angle 40.83°; coefficient identity
645·1148 = 861·430 = 740460 → 215/287 (exact); nb31 phase 1: 76 115
fractions, 32 CROSS ("1 to 2378" at N=500); error budget v2.0: model
+0.078, PRL +0.066 (0.07σ), chiral −0.106 (1.2σ), lattice −0.549
(3.14σ ≈ 3.1σ).

`visualization/generate_fig.ipynb` regenerates all six figures with the same
constants and seeds; sources of each figure are documented in its header.
fig06 panel (a) carries two recomputed checks (3.14σ lattice, 0.40σ PRL).

## Conventions

- MC seeds are fixed (42, 44, 45, 7) and documented per cell.
- Errors in fig06 panel (a) are **reconstructed from the stated agreement
  levels** (PRL: 0.40σ → ±0.030; EPJ A: full Ā_s/Ā_t budget → ±0.20,
  tension 3.14σ ≈ 3.1σ); this is a plotting convention, not a refit result.
  The "~8σ" figure from v1.0 is **superseded** — protocol corrections
  №16–18; see `docs/pyramid_of_habitability_v2.md`, §3 and §6.
- A number becomes a *result* only after an independent clean rerun
  reproduces it.

## Protocol corrections in v2.0 (№16–18)

- **№16 — Hoyle-refit error budget.** Full propagated error (uncertainties
  of Ā_s, Ā_t from EPJ A 2020 included) gives tension **3.1σ**, not the
  "~8σ" claimed in v1.0 (an artifact of an incomplete budget). The chiral
  variant is corrected to **−0.106(15)** (sign argument: −0.572·0.50 **+**
  0.933·0.12 + 0.068); it agrees with the model at ~1σ. The tension is
  localized in the **sign of Ā_t** of the lattice interpolation (+0.33±0.16),
  not in the Hoyle data. Pre-registration (nb30) is untouched.
- **№17 — N-01 statistics.** The "1 to 2378" estimate of v1.0 rested on an
  arbitrary scan bound (N=500). The CROSS-structure frequency is
  N-dependent: 1:2378 (N=500) → 1:4752 (N=1000) → 1:10960 (N=2000); honest
  statement: "order 10⁻³–10⁻⁴, dependent on the specification of the
  hypothesis space". The N-01 observation itself (identity 215/287) is
  exact and unaffected.
- **№18 — falsification criterion №1 restated in strong form.** The fate of
  prediction №1 is decided by the **sign of Ā_t** in the lattice-QCD NN
  sector (threshold Ā_t > +0.17); phase 2 of nb31 is added as the
  replication criterion for N-01.

## License

- Code, notebooks: **MIT** (`LICENSE`).
- Document, figures: **CC BY 4.0** (`LICENSE-DOCS.md`).

---

# Пирамида обитаемости: геометрия обитаемого коридора

**Часть II проекта «Структура/Данные».** Репозиторий содержит воспроизводимое
сопровождение рабочего документа `docs/pyramid_of_habitability_v2.md`:
двухэтапный Монте-Карло конвейер (nb22–nb28) по этажам пирамиды, ветку
устойчивости геометрии (Тесты 0–9), анализатор N-01 (nb31, фазы 1–2),
пре-регистрацию кислородного предсказания (nb30) и внешнюю сверку
с опубликованными рефитами наклона Хойла (∂ε_H/∂M_π = +0.078 из тождества
коэффициентов 215/287).

> **Первая работа.** S. A. Inozemtsev, «Structure and Data: QCA as a
> Framework for Separating Emergent Structure and Contingent Parameters in
> Particle Physics», v14.4 (Final), 11 ноября 2026 — на рецензировании.
> <!-- TODO: вставить DOI / arXiv ID после принятия -->
> Первая статья даёт методологию (8+4+5+4) и сознательно не содержит
> физических предсказаний; настоящая работа применяет методологию и даёт
> первые количественные предсказания.

## Статус

- Первая статья (методология): **на рецензировании** (v14.4, 11.11.2026).
- Эта часть: **приватный репозиторий**; публикация (Zenodo DOI) — только
  после завершения рецензирования первой статьи: метод первым,
  предсказания вторым.
- Письмо с обоими предсказаниями (∂ε_H/∂M_π = +0.078, Q_q(ε_H) ≈ +5 МэВ;
  Q_em^O/|Q_q^O| ≈ 1.498 для состояния 7.1187 МэВ в ¹⁶O) в репозиторий
  **не входит** — частная переписка (ноябрь 2026).
- **Мораторий на переписку** (с 20.12.2026): дополнений к письму нет до
  появления устойчивых внешних данных (§9, §11.4 документа).

## Хронология фиксации

| Дата | Событие |
|---|---|
| 11.11.2026 | Первая статья v14.4 (Final) — на рецензирование |
| 19.11.2026 | nb30: пре-регистрация предсказания №2 (слоты внешних данных **пусты**; штампы в `RESULTS_NB30.json`) |
| 19.11.2026 | nb31 фаза 1: честный нулевой результат (штампы в `RESULTS_NB31.json`) |
| 11.2026    | Письмо с обоими предсказаниями в группу NLEFT (частная переписка; дата письма в почтовом ящике — независимая метка) |
| 20.12.2026 | v2.0: единый ноутбук (72 ячейки, чистый прогон), протокольные исправления №16–18 |

Все файлы v1.0 сохранены без изменений в `legacy/` (в репозиторий не входит).

## Состав репозитория

    pyramid-of-habitability/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE                 (код и ноутбуки: MIT)
    ├── LICENSE-DOCS.md         (документ и рисунки: CC BY 4.0)
    ├── .gitignore
    ├── docs/
    │   ├── pyramid_of_habitability_v2.md — рабочий документ, v2.0
    │   └── PROJECT_STATUS.md             — статус, протокол, честные нули
    ├── notebooks/
    │   └── pyramid_unified_v2_0_full.ipynb — единый ноутбук v2.0:
    │       конвейер nb22–nb28 + robustness v1/v2 + nb30 + nb31 +
    │       бюджет ошибок (72 ячейки; Run all ≈ 15 с)
    ├── visualization/
    │   └── generate_fig.ipynb           — все шесть рисунков; НЕ часть
    │                                      конвейера; трассировка каждого
    │                                      рисунка к ячейке-источнику
    ├── figures/
    │   ├── fig01_corridor.png
    │   ├── fig02_floors.png
    │   ├── fig03_boundary_curvature.png
    │   ├── fig04_width_hierarchy.png
    │   ├── fig05_pc1_angle.png
    │   └── fig06_external_check.png
    ├── RESULTS_NB30.json                — штампы пре-регистрации (19.11.2026)
    └── RESULTS_NB31.json                — штамп нулевого результата фазы 1

## Воспроизведение

Любая среда с Python ≥ 3.10 (Google Colab подходит).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_unified_v2_0_full.ipynb   # Run All

Чистый сквозной прогон (36 код-ячеек, ≈ 15 с) должен пройти все ассерты,
в том числе: фермионный этаж 0.9029 / 0.6690 / 0.2844; химический этаж
0.6361, углерод 0.00760; доля живых миров ≈ 1.2·10⁻³ (H = ±1); углы осей
36.8379° / 56.2792°; угол PC1 40.83°; тождество
645·1148 = 861·430 = 740460 → 215/287 (точно); nb31 фаза 1: 76 115 дробей,
32 CROSS («1 к 2378» при N=500); бюджет ошибок v2.0: модель +0.078,
PRL +0.066 (0.07σ), хиральная −0.106 (1.2σ), решётка −0.549 (3.14σ ≈ 3.1σ).

`visualization/generate_fig.ipynb` перегенерирует все шесть рисунков с теми
же константами и seed; источники каждого рисунка — в заголовке ячейки.
Панель (a) fig06 несёт две пересчитанные проверки (3.14σ решётка, 0.40σ PRL).

## Конвенции

- MC-seed фиксированы (42, 44, 45, 7) и документированы по ячейкам.
- Ошибки на панели (a) fig06 **реконструированы из заявленных уровней
  согласия** (PRL: 0.40σ → ±0.030; EPJ A: полный бюджет Ā_s/Ā_t → ±0.20,
  напряжённость 3.14σ ≈ 3.1σ); это конвенция отрисовки, а не результат
  рефита. Формулировка «~8σ» из v1.0 **заменена** — протокольные
  исправления №16–18; см. `docs/pyramid_of_habitability_v2.md`, §3 и §6.
- Число становится *результатом* только после независимого чистого прогона.

## Протокольные исправления v2.0 (№16–18)

- **№16 — бюджет ошибок рефита Хойла.** Полная propagated-ошибка
  (учёт неопределённостей Ā_s, Ā_t из EPJ A 2020) даёт напряжённость
  **3.1σ**, а не «~8σ» из v1.0 (артефакт неполного бюджета). Хиральный
  вариант исправлен на **−0.106(15)** (аргумент знака: −0.572·0.50 **+**
  0.933·0.12 + 0.068); он согласуется с моделью в ~1σ. Напряжённость
  локализована в **знаке Ā_t** решёточной интерполяции (+0.33±0.16), а не
  в данных Хойла. Пре-регистрация (nb30) не затронута.
- **№17 — статистика N-01.** Оценка «1 к 2378» держалась на произвольной
  границе перебора (N=500). Частота CROSS-структуры зависит от N:
  1:2378 (N=500) → 1:4752 (N=1000) → 1:10960 (N=2000); честная
  формулировка: «порядок 10⁻³–10⁻⁴, зависит от задания пространства
  гипотез». Само наблюдение N-01 (тождество 215/287) точно и не ослаблено.
- **№18 — критерий фальсификации №1 переформулирован в сильной форме.**
  Судьбу предсказания №1 решает **знак Ā_t** в решёточной КХД NN-сектора
  (порог Ā_t > +0.17); фаза 2 nb31 добавлена как критерий репликации N-01.

## Лицензии

- Код, ноутбуки: **MIT** (`LICENSE`).
- Документ, рисунки: **CC BY 4.0** (`LICENSE-DOCS.md`).

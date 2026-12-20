# Pyramid of Habitability: Geometry of the Habitable Corridor

**Part II of the Structure/Data project.** This repository contains the
reproducible companion to the working document
`docs/pyramid_of_habitability_v2.md`: a two-stage Monte Carlo pipeline
mapping the parameter space (α, m_q, δ_D, ε) onto the floors of the
"pyramid of habitability" (fermion floor → chemistry floor → Hoyle-state
floor → oxygen-band floor), a robustness geometry suite (Tests 0–9), and
the external cross-check against published refits of the Hoyle-state slope
(∂ε_H/∂M_π = +0.078 from the coefficient identity 215/287).

> **Predecessor.** This work is a direct continuation of:
> S. A. Inozemtsev, *"Structure and Data: QCA as a Framework for Separating
> Emergent Structure and Contingent Parameters in Particle Physics"*,
> Version 14.4 (Final), November 11, 2026 — currently under review.
> <!-- TODO: insert DOI / arXiv ID here upon acceptance -->
> The framework paper establishes the structure/data classification
> methodology (8 + 4 + 5 + 4 sectors) and deliberately makes **no** new
> physical predictions; the present repository applies that methodology and
> yields the first quantitative predictions.

> **This part.** Zenodo record (public metadata, restricted files):
> **DOI [10.5281/zenodo.25446814](https://doi.org/10.5281/zenodo.25446814)**,
> deposited 2026-12-20. Files are restricted until refereeing of the first
> paper of the project is complete.

## Fixation chronology (independent timestamps)

| Date | Event | Independent marker |
|---|---|---|
| 2026-11-11 | First paper v14.4 (Final) — under review | manuscript timestamp |
| 2026-11-19 | nb30: both predictions pre-registered (external-data slots empty) | `RESULTS_NB30.json`, commit history |
| 2026-11-19 | nb31 phase 1: honest zero result (anchor inventory incomplete) | `RESULTS_NB31.json`, commit history |
| 2026-11 (late) | Letter with both predictions sent to the NLEFT group (private communication; not included in the repository) | mailbox timestamp |
| 2026-12-20 | v2.0: error-budget revision (№16–18), unified notebook (72 cells, run-all clean) | commit history (this repository) |
| 2026-12-20 | Zenodo deposit with restricted files | DOI 10.5281/zenodo.25446814 |

## Status

## Status

- First paper (methodology): **under review**.
- This part: **public repository**, opened 2026-12-20 by the author's
  decision — before refereeing of the first paper — to make the
  pre-registered predictions (stamps 2026-11-19) publicly verifiable.
- Zenodo deposit: DOI 10.5281/zenodo.25446814 (open access).
- The letter containing the first prediction (∂ε_H/∂M_π = +0.078,
  Q_q(ε_H) ≈ +5 MeV) is **not included** in this repository; it is cited
  in the document as a private communication (November 2026).


## Protocol corrections in v2.0 (№16–18)

All three weaken or sharpen the "sensational" formulations of v1.0 and
**none** touches the pre-registered predictions (nb30 stamps 2026-11-19
are intact).

- **№16 — Hoyle refit error budget.** The v1.0 tension "≈8σ" was an artifact
  of an incomplete error budget. With the full propagated uncertainty
  (EPJ A 2020): chiral estimate −0.106(15) — agreement ≈1.2σ with the model;
  lattice interpolation −0.549 — tension **3.14σ ≈ 3.1σ** (0.627/±0.20).
  The tension is localized in the **sign of Ā_t** of the lattice
  interpolation (+0.33±0.16, opposite sign to chiral estimates), not in the
  Hoyle data.
- **№17 — N-01 statistics (nb31).** The "1-in-2378" figure was an artifact
  of the search cutoff N=500. Honest N-dependent statement: CROSS-structure
  frequency falls with the cutoff (0.042% at N=500 → 0.0091% at N=2000) —
  a property of the hypothesis space, not a constant.
- **№18 — falsification criterion №1 strengthened.** It now states *where*
  the question is decided (lattice QCD NN sector) and what to measure:
  threshold Ā_t > +0.17 refutes the predicted +0.078.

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
    │   ├── pyramid_unified_v2_0_full.ipynb — unified notebook (72 cells,
    │   │                                     pipeline nb22–nb28 + robustness
    │   │                                     v1/v2 + nb31 + nb30 + budget)
    │   ├── nb30_oxygen_prediction.ipynb    — pre-registration (slots empty)
    │   └── nb31_twin_prime_test.ipynb      — N-01 analyzer + phase 1
    ├── visualization/
    │   └── generate_fig.ipynb           — all six figures; NOT part of the
    │                                      pipeline; traces every figure to
    │                                      its source cell
    ├── RESULTS_NB30.json                — prediction stamps, 2026-11-19
    ├── RESULTS_NB31.json                — phase-1 zero-result stamp
    └── figures/
        ├── fig01_corridor.png
        ├── fig02_floors.png
        ├── fig03_boundary_curvature.png
        ├── fig04_width_hierarchy.png
        ├── fig05_pc1_angle.png
        └── fig06_external_check.png

`legacy/` (v1.0 files, archive snapshots, drafts, correspondence) is
deliberately excluded from the repository — see `.gitignore`.

## Reproduction

Any environment with Python ≥ 3.10 works (Google Colab is fine).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_unified_v2_0_full.ipynb   # Run All

The unified notebook contains **assertions on the reference values** from
`PROJECT_STATUS.md`; a clean end-to-end run must pass all of them.
Reference markers: fermion floor 0.9029 / 0.6690 / 0.2844; chemistry floor
0.6361, carbon 0.00760; habitable volume 0.00121 (H = ±1); axis angles
36.8379° / 56.2792°; coefficient identity 645·1148 = 861·430 = 740460 →
215/287; Hoyle budget (PRL: +0.066; chiral: −0.106; lattice: −0.549);
fig06 tension 3.14σ.

`visualization/generate_fig.ipynb` regenerates all six figures with the same
constants and seeds; sources of each figure are documented in its header.

## Conventions

- MC seeds are fixed (42, 44, 45, 7) and documented per cell.
- Errors in fig06 panel (a) are **reconstructed from the stated agreement
  levels** (PRL: 0.40σ → ±0.030; EPJ A lattice: full Ā_s/Ā_t budget →
  ±0.20, tension 3.14σ); this is a plotting convention, not a refit result,
  and is stated in both the figure caption and the generating cell. The
  v1.0 convention ("~8σ → ±0.078") is superseded by correction №16.
- A number becomes a *result* only after an independent clean rerun
  reproduces it.

## License

- Code, notebooks: **MIT** (`LICENSE`).
- Document, figures: **CC BY 4.0** (`LICENSE-DOCS.md`).

---

# Пирамида обитаемости: геометрия обитаемого коридора

**Часть II проекта «Структура/Данные».** Репозиторий содержит воспроизводимое
сопровождение рабочего документа `docs/pyramid_of_habitability_v2.md`:
двухэтапный Монте-Карло конвейер по этажам пирамиды, ветку устойчивости
геометрии (Тесты 0–9) и внешнюю сверку с опубликованными рефитами наклона
Хойла (∂ε_H/∂M_π = +0.078 из тождества коэффициентов 215/287).

> **Первая работа.** S. A. Inozemtsev, «Structure and Data: QCA as a
> Framework for Separating Emergent Structure and Contingent Parameters in
> Particle Physics», v14.4 (Final), 11 ноября 2026 — на рецензировании.
> <!-- TODO: вставить DOI / arXiv ID после принятия -->
> Первая статья даёт методологию (8+4+5+4) и сознательно не содержит
> физических предсказаний; настоящая работа применяет методологию и даёт
> первые количественные предсказания.

> **Настоящая часть.** Zenodo-запись (метаданные публичны, файлы закрыты):
> **DOI [10.5281/zenodo.25446814](https://doi.org/10.5281/zenodo.25446814)**,
> депонирована 20.12.2026. Файлы открываются после завершения рецензирования
> первой статьи проекта.

## Хронология фиксации (независимые временные метки)

| Дата | Событие | Независимая метка |
|---|---|---|
| 11.11.2026 | Первая статья v14.4 (Final) — на рецензировании | штамп рукописи |
| 19.11.2026 | nb30: оба предсказания пре-регистрированы (слоты внешних данных пусты) | `RESULTS_NB30.json`, история коммитов |
| 19.11.2026 | nb31 фаза 1: честный нулевой результат (инвентаризация якорей не завершена) | `RESULTS_NB31.json`, история коммитов |
| конец ноября 2026 | Письмо с обоими предсказаниями направлено в группу NLEFT (частная переписка; в репозиторий не входит) | штамп почтового ящика |
| 20.12.2026 | v2.0: пересчёт бюджета ошибок (№16–18), единый ноутбук (72 ячейки, чистый Run all) | история коммитов этого репозитория |
| 20.12.2026 | Депонирование на Zenodo, файлы закрыты | DOI 10.5281/zenodo.25446814 |

**Статус:** репозиторий публичный, открыт 20.12.2026 по решению автора —
до завершения рецензирования первой статьи, чтобы пре-регистрация
(штампы 2026-11-19) стала публично проверяемой. Zenodo:
DOI 10.5281/zenodo.25446814 (открытый доступ). Письмо с первым
предсказанием в репозиторий **не входит** (частная переписка, ноябрь 2026).


## Протокольные исправления v2.0 (№16–18)

Все три ослабляют или уточняют «сенсационные» формулировки v1.0 и **ни одно**
не затрагивает пре-регистрацию (штампы nb30 от 19.11.2026 целы).

- **№16 — бюджет ошибок рефита Хойла.** «~8σ» из v1.0 — артефакт неполного
  бюджета. С полной propagated-ошибкой (EPJ A 2020): хиральная оценка
  −0.106(15) — согласие ≈1.2σ с моделью; решёточная интерполяция −0.549 —
  напряжённость **3.14σ ≈ 3.1σ** (0.627/±0.20). Напряжённость локализована
  в **знаке Ā_t** решёточной интерполяции (+0.33±0.16, противоположный знак
  к хиральным оценкам), а не в данных Хойла.
- **№17 — статистика N-01 (nb31).** «1 к 2378» — артефакт границы перебора
  N=500. Честная N-зависимая формулировка: частота CROSS-структуры падает с
  ростом границы (0.042% при N=500 → 0.0091% при N=2000) — свойство задания
  пространства гипотез, а не константа.
- **№18 — критерий фальсификации №1 усилен.** Теперь указано, *где* решается
  вопрос (решёточная КХД NN-сектора) и что измерять: порог Ā_t > +0.17
  опровергает предсказанные +0.078.

**Воспроизведение:** `pip install -r requirements.txt`, затем «Выполнить
все» в `notebooks/pyramid_unified_v2_0_full.ipynb`; все эталонные ассерты
должны пройти. Рисунки — через `visualization/generate_fig.ipynb`.

**Папка `legacy/` в репозиторий не входит** (см. `.gitignore`).

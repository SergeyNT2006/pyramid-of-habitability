# Pyramid of Habitability: Geometry of the Habitable Corridor

**Part II of the Structure/Data project.** This repository contains the
reproducible companion to the working document
`docs/pyramid_of_habitability_v2.md`: a two-stage Monte Carlo pipeline
(nb22–nb28) mapping the parameter space (α, m_q, δ_D, ε) onto the floors of
the "pyramid of habitability" (fermion floor → chemistry floor → Hoyle-state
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

## Status

- First paper (methodology): **under review**.
- This part: **private repository**; public release (Zenodo DOI) is planned
  only after the first paper's refereeing is complete, to keep the correct
  order: method first, predictions second.
- The letter containing the first prediction (∂ε_H/∂M_π = +0.078,
  Q_q(ε_H) ≈ +5 MeV) is **not included** in this repository; it is cited in
  the document as a private communication (November 2026).

## Timeline of fixation (v2.0)

| Date | Event |
|---|---|
| 2026-11-11 | First paper v14.4 (Final) submitted for review |
| 2026-11-19 | **Pre-registration**: RESULTS_NB30.json stamped — predictions 430/287 (= 1.498258) and Q_q(ε_H) ≈ 5.44 MeV fixed before any external data; external-data slots empty |
| 2026-11-19 | RESULTS_NB31.json stamped — phase 1 (N-01 analyzer) complete; phase 2 recorded as an **honest zero result** (anchors not yet extracted) |
| 2026-11    | Letter with the first prediction sent to an external research group (private communication) |
| 2026-12-20 | **v2.0**: protocol corrections №16–18; unified notebook replaces the notebook series |

## Protocol corrections (v2.0, summary)

- **№16.** The v1.0 "~8σ" tension figure for the EPJ A refit is superseded.
  The full error budget, propagating the published uncertainties of
  Ā_s = 0.54(24) and Ā_t = +0.33(16) (EPJ A 56 (2020) 89, Eq. (19)),
  gives ∂ε_H/∂M_π = −0.549 ± 0.20 and a tension of **3.1σ** with the model
  value +0.078. The chiral estimate (Eq. (17): Ā_s = 0.50(23),
  Ā_t = −0.12(08)) yields −0.106(15), consistent with the model at ~1σ.
  Pre-registration (nb30) is unaffected: it contains no error budget.
- **№17.** The "1 in 2378" frequency figure (nb31 phase 1) is superseded by
  an explicit N-dependence: 1/2378 (N = 500) → 1/4752 (N = 1000) →
  1/10960 (N = 2000). Honest phrasing: "order 10⁻³–10⁻⁴, dependent on the
  chosen hypothesis space".
- **№18.** Falsification criterion 1 is restated in its stronger form:
  the fate of prediction 1 is decided in lattice-QCD NN-sector determinations
  of Ā_t (threshold Ā_t > +0.17 at 2σ from zero), not by NLEFT.

The full list of corrections (№1–№18) and the honest-failures log are in
`docs/pyramid_of_habitability_v2.md` (§ Protocol).

## Repository layout

    pyramid-of-habitability/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE                 (code & notebooks: MIT)
    ├── LICENSE-DOCS.md         (document & figures: CC BY 4.0)
    ├── .gitignore
    ├── docs/
    │   ├── pyramid_of_habitability_v2.md  — the working document, v2.0
    │   │                                    (v1.0 preserved in legacy/)
    │   ├── PROJECT_STATUS.md              — status, protocol, honest failures list
    │   └── RESULTS_GEOMETRY.md            — full geometry results incl. §13–§15
    ├── notebooks/
    │   ├── pyramid_unified_v2_0_full.ipynb — unified notebook (all branches,
    │   │                                     Run all ≈ 15 s, zero errors)
    │   ├── nb30_oxygen_prediction.ipynb    — pre-registration (slots empty)
    │   └── nb31_twin_prime_test.ipynb      — N-01 analyzer + phase 2
    ├── RESULTS_NB30.json   — pre-registration stamp, 2026-11-19 06:18
    ├── RESULTS_NB31.json   — phase 1 zero-result stamp, 2026-11-19 06:52
    ├── visualization/
    │   └── generate_fig.ipynb           — all six figures; NOT part of the
    │                                      pipeline; traces every figure to its
    │                                      source cell
    └── figures/
        ├── fig01_corridor.png
        ├── fig02_floors.png
        ├── fig03_boundary_curvature.png
        ├── fig04_width_hierarchy.png
        ├── fig05_pc1_angle.png
        └── fig06_external_check.png      — regenerated under the v2.0 budget
                                            (panel (b) unchanged)

`legacy/` (archive snapshots, drafts, correspondence, v1.0 documents) is
deliberately excluded from the repository — see `.gitignore`.

## Reproduction

Any environment with Python ≥ 3.10 works (Google Colab is fine).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_unified_v2_0_full.ipynb   # Run All

The unified notebook covers all branches in one namespace (pipeline
nb22–nb28, robustness v1 tests not covered by v2, nb31 phase 1 + N-dependent
frequency scan, nb30 pre-registration, the v2.0 error budget) and runs clean
end-to-end. Every notebook contains **assertions on the reference values**
from `PROJECT_STATUS.md`. Reference markers: fermion floor 0.9029 / 0.6690 /
0.2844; chemistry floor 0.6361, carbon 0.00760; habitable volume 0.00121
(H = ±1); axis angles 36.8379° / 56.2792°; coefficient identity
645·1148 = 861·430 = 740460 → 215/287; budget values +0.066 (0.07σ),
−0.106 (1.22σ), −0.549 (3.09σ).

`visualization/generate_fig.ipynb` regenerates all six figures with the same
constants and seeds; sources of each figure are documented in its header.
FIG06 uses the v2.0 budget (panel (a)); panel (b) CIs are taken from the
refit publications themselves and are unaffected by correction №16.

## Conventions

- MC seeds are fixed (42, 44, 45, 7) and documented per cell.
- Errors in fig06 panel (a) are **reconstructed from the stated agreement
  levels** (PRL: 0.40σ → ±0.030; EPJ A: full Ā_s/Ā_t budget → ±0.20,
  tension 3.1σ); this is a plotting convention, not a refit result, and is
  stated in both the figure caption and the generating cell. The v1.0
  convention ("~8σ → ±0.078") is superseded by protocol correction №16 and
  is retained only as a historical reference in captions.
- A number becomes a *result* only after an independent clean rerun
  reproduces it.

## License

- Code, notebooks: **MIT** (`LICENSE`).
- Document, figures: **CC BY 4.0** (`LICENSE-DOCS.md`).

---

# Пирамида обитаемости: геометрия обитаемого коридора

**Часть II проекта «Структура/Данные».** Репозиторий содержит воспроизводимое
сопровождение рабочего документа `docs/pyramid_of_habitability_v2.md`:
двухэтапный Монте-Карло конвейер (nb22–nb28) по этажам пирамиды, ветку
устойчивости геометрии (Тесты 0–9) и внешнюю сверку с опубликованными
рефитами наклона Хойла (∂ε_H/∂M_π = +0.078 из тождества коэффициентов
215/287).

> **Первая работа.** S. A. Inozemtsev, «Structure and Data: QCA as a
> Framework for Separating Emergent Structure and Contingent Parameters in
> Particle Physics», v14.4 (Final), 11 ноября 2026 — на рецензировании.
> <!-- TODO: вставить DOI / arXiv ID после принятия -->
> Первая статья даёт методологию (8+4+5+4) и сознательно не содержит
> физических предсказаний; настоящая работа применяет методологию и даёт
> первые количественные предсказания.

**Статус:** репозиторий приватный до завершения рецензирования первой
статьи. Письмо с первым предсказанием в репозиторий **не входит**
(частная переписка, ноябрь 2026) — в документе цитируется как private
communication.

## Хронология фиксации (v2.0)

| Дата | Событие |
|---|---|
| 2026-11-11 | Первая статья v14.4 (Final) отправлена на рецензирование |
| 2026-11-19 | **Пре-регистрация**: RESULTS_NB30.json — предсказания 430/287 (= 1.498258) и Q_q(ε_H) ≈ 5.44 МэВ зафиксированы до любых внешних данных; слоты внешних данных пусты |
| 2026-11-19 | RESULTS_NB31.json — фаза 1 (анализатор N-01) завершена; фаза 2 зафиксирована как **честный нулевой результат** (якоря не извлечены) |
| 2026-11    | Письмо с первым предсказанием отправлено внешней исследовательской группе (частная переписка) |
| 2026-12-20 | **v2.0**: протокольные исправления №16–18; единый ноутбук заменяет серию ноутбуков |

## Протокольные исправления (v2.0, сводка)

- **№16.** Цифра «~8σ» из v1.0 заменена. Полный бюджет ошибок с опубликованными
  неопределённостями Ā_s = 0.54(24) и Ā_t = +0.33(16) (EPJ A 56 (2020) 89,
  уравнение (19)) даёт ∂ε_H/∂M_π = −0.549 ± 0.20 и напряжённость **3.1σ**
  с модельным значением +0.078. Хиральная оценка (уравнение (17):
  Ā_s = 0.50(23), Ā_t = −0.12(08)) даёт −0.106(15) — согласие с моделью
  на уровне ~1σ. Пре-регистрация (nb30) не затронута: бюджета ошибок в ней нет.
- **№17.** Формулировка «1 к 2378» (nb31, фаза 1) заменена явной N-зависимостью:
  1/2378 (N = 500) → 1/4752 (N = 1000) → 1/10960 (N = 2000). Честная
  формулировка: «порядок 10⁻³–10⁻⁴, зависит от задания пространства гипотез».
- **№18.** Критерий фальсификации №1 переформулирован в сильной форме:
  судьбу предсказания №1 решают решёточно-кхд определения Ā_t в NN-секторе
  (порог Ā_t > +0.17 при 2σ от нуля), а не NLEFT.

Полный список исправлений (№1–№18) и журнал честных неудач — в
`docs/pyramid_of_habitability_v2.md` (раздел «Протокол»).

## Структура репозитория

    pyramid-of-habitability/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE                 (код и ноутбуки: MIT)
    ├── LICENSE-DOCS.md         (документы и рисунки: CC BY 4.0)
    ├── .gitignore
    ├── docs/
    │   ├── pyramid_of_habitability_v2.md  — рабочий документ, v2.0
    │   │                                    (v1.0 сохранён в legacy/)
    │   ├── PROJECT_STATUS.md              — статус, протокол, честные неудачи
    │   └── RESULTS_GEOMETRY.md            — полные результаты геометрии, §13–§15
    ├── notebooks/
    │   ├── pyramid_unified_v2_0_full.ipynb — единый ноутбук (все ветки,
    │   │                                     Run all ≈ 15 с, ноль ошибок)
    │   ├── nb30_oxygen_prediction.ipynb    — пре-регистрация (слоты пусты)
    │   └── nb31_twin_prime_test.ipynb      — анализатор N-01 + фаза 2
    ├── RESULTS_NB30.json   — штамп пре-регистрации, 2026-11-19 06:18
    ├── RESULTS_NB31.json   — штамп нулевого результата фазы 1, 2026-11-19 06:52
    ├── visualization/
    │   └── generate_fig.ipynb           — все шесть рисунков; НЕ часть
    │                                      конвейера; трассировка каждого
    │                                      рисунка к ячейке-источнику
    └── figures/
        ├── fig01_corridor.png
        ├── fig02_floors.png
        ├── fig03_boundary_curvature.png
        ├── fig04_width_hierarchy.png
        ├── fig05_pc1_angle.png
        └── fig06_external_check.png      — перегенерирована в бюджете v2.0
                                            (панель (b) без изменений)

Папка `legacy/` (архивные снимки, черновики, переписка, документы v1.0)
в репозиторий не входит — см. `.gitignore`.

## Воспроизведение

Любая среда с Python ≥ 3.10 (Google Colab подходит).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_unified_v2_0_full.ipynb   # Run All

Единый ноутбук покрывает все ветки в одном пространстве имён (конвейер
nb22–nb28, тесты v1, не покрытые v2, nb31 фаза 1 + N-зависимость частоты,
nb30 пре-регистрация, бюджет ошибок v2.0) и проходит Run all без ошибок.
Все ноутбуки содержат **ассерты на эталонные значения** из
`PROJECT_STATUS.md`. Эталоны: фермионный этаж 0.9029 / 0.6690 / 0.2844;
химический этаж 0.6361, углерод 0.00760; объём обитаемости 0.00121
(H = ±1); углы осей 36.8379° / 56.2792°; тождество коэффициентов
645·1148 = 861·430 = 740460 → 215/287; бюджет: +0.066 (0.07σ),
−0.106 (1.22σ), −0.549 (3.09σ).

`visualization/generate_fig.ipynb` перегенерирует все шесть рисунков с теми
же константами и seed; источники каждого рисунка — в его заголовке. FIG06
использует бюджет v2.0 (панель (a)); CI панели (b) взяты из самих рефитов
и от исправления №16 не зависят.

## Конвенции

- MC seed фиксированы (42, 44, 45, 7) и задокументированы по ячейкам.
- Ошибки в панели (a) fig06 **восстановлены из заявленных уровней согласия**
  (PRL: 0.40σ → ±0.030; EPJ A: полный бюджет Ā_s/Ā_t → ±0.20, напряжённость
  3.1σ); это конвенция отрисовки, а не результат рефита, и она указана и в
  подписи рисунка, и в генерирующей ячейке. Конвенция v1.0 («~8σ → ±0.078»)
  заменена исправлением №16 и сохранена только как историческая ссылка в
  подписях.
- Число становится *результатом* только после независимого чистого прогона,
  который его воспроизводит.

## Лицензия

- Код, ноутбуки: **MIT** (`LICENSE`).
- Документ, рисунки: **CC BY 4.0** (`LICENSE-DOCS.md`).

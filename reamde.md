# Pyramid of Habitability: Geometry of the Habitable Corridor

**Part II of the Structure/Data project.** This repository contains the
reproducible companion to the working document
`docs/pyramid_of_habitability.md`: a two-stage Monte Carlo pipeline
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

## Repository layout

    pyramid-of-habitability/
    ├── README.md
    ├── requirements.txt
    ├── LICENSE                 (code & notebooks: MIT)
    ├── LICENSE-DOCS.md         (document & figures: CC BY 4.0)
    ├── .gitignore
    ├── docs/
    │   ├── pyramid_of_habitability.md   — the working document, v1.0
    │   ├── PROJECT_STATUS.md            — status, protocol, honest failures list
    │   └── RESULTS_GEOMETRY.md          — full geometry results incl. §13–§15
    ├── notebooks/
    │   ├── pyramid_nb22_nb28.ipynb      — main pipeline (8 notes, 21 clean runs)
    │   ├── robustness_geometry_v1.ipynb — Tests 0–4
    │   └── robustness_geometry_v2.ipynb — Tests 5–9 (FIXED boundary functions)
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
        └── fig06_external_check.png

`legacy/` (archive snapshots, drafts, correspondence) is deliberately
excluded from the repository — see `.gitignore`.

## Reproduction

Any environment with Python ≥ 3.10 works (Google Colab is fine).

    pip install -r requirements.txt
    jupyter notebook notebooks/pyramid_nb22_nb28.ipynb   # Run All

Every notebook contains **assertions on the reference values** from
`PROJECT_STATUS.md`; a clean end-to-end run must pass all of them. Reference
markers: fermion floor 0.9029 / 0.6690 / 0.2844; chemistry floor 0.6361,
carbon 0.00760; habitable volume 0.00121 (H = ±1); axis angles 36.8379° /
56.2792°; coefficient identity 645·1148 = 861·430 = 740460 → 215/287.

`visualization/generate_fig.ipynb` regenerates all six figures with the same
constants and seeds; sources of each figure are documented in its header.

## Conventions

- MC seeds are fixed (42, 44, 45, 7) and documented per cell.
- Errors in fig06 panel (a) are **reconstructed from the stated agreement
  levels** (PRL: 0.40σ → ±0.030; EPJ A: ~8σ → ±0.078); this is a plotting
  convention, not a refit result, and is stated in both the figure caption
  and the generating cell.
- A number becomes a *result* only after an independent clean rerun
  reproduces it.

## License

- Code, notebooks: **MIT** (`LICENSE`).
- Document, figures: **CC BY 4.0** (`LICENSE-DOCS.md`).

---

# Пирамида обитаемости: геометрия обитаемого коридора

**Часть II проекта «Структура/Данные».** Репозиторий содержит воспроизводимое
сопровождение рабочего документа `docs/pyramid_of_habitability.md`:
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

**Воспроизведение:** `pip install -r requirements.txt`, затем «Выполнить
все» в ноутбуках `notebooks/`; все эталонные ассерты должны пройти.
Рисунки — через `visualization/generate_fig.ipynb`.

**Папка `legacy/` в репозиторий не входит** (см. `.gitignore`).

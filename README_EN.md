English | [简体中文](README.md)

> Source archive: `碳循科研工作台-3.3.1.zip`. Relative paths mentioned below (such as `docs/...` or `mini/`) refer to locations inside the extracted `CarbonLab-dev/` folder. Chinese document filenames remain unchanged so links match the archive contents.

---

# CarbonLab — Intelligent Decision Support System for Harmless Treatment and Resource Recovery of Hazardous By-products from Organic Synthesis

Research prototype v3.3.1 (default interface in Simplified Chinese). Includes local web app and WeChat Mini Program source code. Requires no GPU, paid API, or API keys. Training data and simulated process parameters are kept strictly separate. **Output from this software must never replace environmental monitoring, process design, safety review, or emission permitting.**

## Starting on Mac

Always use `start.command` in the project directory for startup. The joint-optimization entry point is `演示联合优化.command` (Demonstrate Joint Optimization); both share the same computation code, workbench, and local database. Keep historical delivery archives as backups. See [Fix Notes and Review Criteria](docs/联合优化与实验闭环.md) (in Chinese).

1. Extract the full archive and install Python 3.12. In Terminal, type `cd` followed by a space, drag the extracted project folder into the Terminal window, and press Return.
2. Run `bash start.command`. The first run installs dependencies online; afterwards it listens only on the local machine by default. The script tries port `8000` first and automatically picks a free port if `8000` is occupied. Once ready, your Mac will try to open the page automatically, or you can open the full URL printed in Terminal. For WeChat Mini Program debugging, make sure the port in `mini/app.js` matches this server port. Keep the Terminal window open; press `Ctrl+C` to stop. **Do not open `web/index.html` directly.**
3. On Windows, run `py -3.12 -m venv .venv` in the project directory, then run `.venv\Scripts\python.exe -m pip install -r requirements.txt` and `.venv\Scripts\python.exe -m uvicorn api:app` in sequence.
4. Click Compute and Generate Report (计算并生成报告). In the default simulated batch, Route B yields 0.637 kg of qualified target product, −10 MJ net energy, and 3 yuan net profit. If you uncheck the safety review for Route B and recalculate, Route B must be excluded. Click New Custom Batch (新建自录批次) to clear the sample data; when no process data is available, check composition-screening-only (仅筛查组成). Printing can be saved as PDF, and full data can be exported as JSON. History stores the most recent 30 inputs, and recalculations use the current model.
5. The original single-file interactive demo is preserved in `index.html` and at `/legacy` (for teaching purposes only). The main application is served by `api.py`. If the extracted archive includes a Git history bundle, you can create a separate development checkout with `git clone -b feature/decision-lab history.bundle carbon-dev`.

## WeChat Mini Program

Start the same backend server, then import the `mini` folder using WeChat DevTools. `touristappid` is a guest placeholder for local debugging only — use your own test AppID if DevTools asks for one. In the simulator, requests go to `http://127.0.0.1:8000` configured in `mini/app.js`; skip the domain whitelist check during local development only. If proxy issues occur, verify your loopback address. You can switch between known compositions and the four reaction templates, enter multi-component mixtures, view structures, risks, and the four routes, and copy JSON to the clipboard. Use the web app for advanced weights, history, printing, full source provenance, and effect editing. Simulator, physical-device, and release workflows **have not yet undergone acceptance testing**. On a physical phone, the loopback address points to the phone itself. Production use requires deploying an authenticated HTTPS backend, configuring a legal domain and a real AppID, enabling domain validation, and completing platform review. **Never expose the current development server directly to the public internet.** No paid server is needed just to try it out.

## API and Reproducibility

- `GET /api/config` returns the substance library, templates, model metrics, and full simulated input. `GET /api/structure?q=CCO` returns base64-encoded structure PNG, molecular formula, molar mass, and screening results. `GET /api/predict?smiles=CCO` runs standalone inference. URL-encode special characters.
- `POST /api/analyze` accepts a JSON payload with the same structure as `example.json` and returns `case`, `molecules`, `candidates`, `risks`, `methods`, `paths`, `rows`, `picks`, `metrics`, and `sources`. Pass an empty array when there are no routes; the first row is the target substance. Errors return HTTP 422 with `detail`. Try it at `http://127.0.0.1:8000/docs`, or run:
  `curl -H "Content-Type: application/json" --data-binary @example.json http://127.0.0.1:8000/api/analyze`
- Activate the environment with `source .venv/bin/activate`. Run `python qsar.py CCO` for standalone inference. `python train.py` automatically downloads and verifies data and rebuilds the two files under `models/` — **back up existing models first and restart the server after training**. Only load trusted `joblib` files; never load untrusted model weights. Run `python case_report.py` to recompute the case report.
- Run `python -m unittest discover -s tests -v` to cover core logic and API endpoints. Optionally, with Node 20+, run `node test.mjs`. For browser acceptance tests, install Playwright and Chromium separately, then run `bash tests/browser.sh` or set `CHROME` to an existing browser path. Tests include a Node-based mock of the WeChat API, which is not equivalent to native WeChat rendering.
- Tech stack: Python 3.12 + RDKit for validation and drawing, scikit-learn for classification, and FastAPI for unified input validation; the static web frontend and WeChat Mini Program consume the same JSON. Basic calculations can be reproduced offline; experimental records and project snapshots use local SQLite. The API has **no user authentication** and assumes a local-machine trust boundary. Access logs may record structure queries — run in a controlled environment if handling confidential research data.

## Research Documentation

See `docs/研究手册.md` (Research Handbook), `docs/验证方案.md` (Validation Plan), `docs/记录模板.csv` (Record Template), `docs/案例.md` (Case Studies), `models/metrics.json`, and `PROGRESS.md` (all inside the archive). The knowledge base lives in `knowledge.py`. Whenever adding a substance, review its name, structure, source, and medium applicability — do not simply expand the ranking whitelist.

## Experimental Data and Validation

Copy `docs/实测导入.csv` to `data/observations.csv`. Each row summarizes one independent batch: `batch` is the global batch ID, `source` is the original record ID; `method`, `device`, and `matrix` are the analytical method, apparatus, and matrix; `target` is the target substance; `route` is `B` or `D`. Volume is in L, concentration in mg/L, residual and recovered-liquid mass in kg; purity and specifications are percentages; set `qualified` to 1 or 0 and `origin` to 实测 (measured). Do not import non-detects or missing measurements. Aggregate technical replicates according to pre-specified rules first, and keep original spectra and complete record templates.

- `.venv/bin/python study.py import data/observations.csv` — transactional import; duplicate batch/route/target combinations cause a rollback.
- `.venv/bin/python study.py list` — view local SQLite records and computed results.
- `.venv/bin/python study.py evaluate` — run exploratory validation. Recompute after adding new batches. Use within a single defined research scope; execution stops if devices or routes are mixed. See `EXPERIMENT_DESIGN.md` for details.
- For Route D, total resource value includes waste-heat revenue; `heat_value` is only for listing that waste-heat portion separately. When the recovered product is non-compliant, only verifiable waste-heat revenue may be entered.

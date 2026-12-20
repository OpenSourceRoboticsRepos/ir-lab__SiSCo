# CLAUDE.md

## What this is

SiSCo (IROS 2024, "SiSCo: Signal Synthesis for Effective Human-Robot Communication via Large Language
Models", arXiv 2409.13927). An LLM pipeline that turns a robot's "I am stuck" task description into
visual signals: a TaskMaster prompt splits the task into prompts for ObjectVSS (an SVG icon of the object),
InstructionVSS (an SVG trajectory plus start/goal positions and an orientation) and NLSS (four bullet
points of natural language). The SVGs are rasterised with cairosvg and composited with OpenCV for a
projector (VSIntPro) or a monitor (VSM). The paper used GPT-4-Turbo through the OpenAI API and evaluated
SiSCo in a user study with a UR5 robot.

## Layout

- `context/core.py`: the prompt builders (`generate_task_master_prompt`, `generate_obj_vss_prompt`,
  `generate_inst_vss_prompt`, `generate_nlis_prompt`); `context/context4task.py`: task description text.
- `llm_utils.py`: `LLM_UTILS` (OpenAI client, model aliases, `4.0-turbo` -> `gpt-4-1106-preview`; pickle
  cache of answers in `.cache/` keyed by a SHA-256 of model, temperature and messages; unused Gemini path).
- `utils.py`: SVG extraction, `svg_to_cv`, `get_start_goal_orientation`, `animated_image`.
- `sisco_vis.py`: GUI (PySimpleGUI) + OpenCV window demo of one synthesised signal.
- `human_robot_teaming_exp.py`, `robot/`, `mixed_reality/`: the user-study experiment (UR5 via ROS
  `irl_robots`, projector calibration, camera); needs the real hardware.
- `config.py`: cache/SVG dirs (created inside the repo at import), icon size 180x180.

## Build and run (Docker)

```bash
docker build -t osrr/ir-lab__sisco:demo .
mkdir -p models out
docker run --rm --gpus all --cpus=3 --user "$(id -u):$(id -g)" \
  -v "$PWD/models:/models" -v "$PWD/out:/out" -e DEMO_OUT=/out osrr/ir-lab__sisco:demo
```

- `Dockerfile`: `ros:noetic-ros-base` (Ubuntu 20.04, Python 3.8, rospy, as the README asks) + the
  Ollama binary copied from `ollama/ollama:0.13.5`. Pinned pip versions; PySimpleGUI 4.60.5 is gone from
  PyPI, so FreeSimpleGUI is aliased to it by the demo script.
- `docker/run_demo.sh`: starts `ollama serve`, pulls `DEMO_MODEL` (default `qwen2.5-coder:7b`),
  copies it to the name `gpt-4-1106-preview` and points the unchanged OpenAI client at it with
  `OPENAI_BASE_URL`; then runs `docker/sisco_demo.py`.
- `docker/sisco_demo.py`: runs `SiSCo_Vis.synthesize_signals` and `SiSCo_Vis.display_signal`
  (OpenCV window calls replaced by frame recorders) on the six problems of the paper's Table I, writes
  the LLM answers, icons, last animation frame and full composite per problem plus `summary.json`, and
  prints `[demo] RESULT: PASS|FAIL`.
- CPU only works too (`-e NVIDIA_VISIBLE_DEVICES=void`), only slower.

## Notes

- No upstream file is modified. The paid OpenAI API is replaced by a local open-weight model, so the
  signals are not GPT-4-Turbo's; the user-study numbers (Tables II, III) cannot be reproduced.
- `animated_image` is called with alpha1..3 increased together (delta 0.08), so a fade-in shows only the
  start icon for 12 frames; trajectory and goal icon appear together in the 13th (last) frame, because
  `animated_image` bumps its local alpha1/alpha2 before testing the next stage. The demo saves that last
  frame and, separately, the plain sum of the three layers.

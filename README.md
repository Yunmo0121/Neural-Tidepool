# Neural Tidepool

[Open Lab 1 / 进入实验室](https://yunmo0121.github.io/Neural-Tidepool/lab1.html) · [Methods / 实验方法](https://yunmo0121.github.io/Neural-Tidepool/methods.html) · [English](#english) · [中文](#中文)

![Lab 1 with stimulus controls, a neuron animation and an oscilloscope](docs/assets/screenshot.png)

## English

Neural Tidepool is a browser lab for computational neuroscience. In **Lab 1: Single Neuron**, you can inject current into a leaky integrate-and-fire (LIF) neuron, measure its spikes on an oscilloscope and compare the results with theory.

The lab provides six input waveforms, guided experiments on firing thresholds and refractory periods, and a notebook that can record or restore a run. The browser engine offers event-driven integration and forward Euler for comparison. An independent Python implementation can reproduce saved runs, and tests check both engines against each other and against analytical results.

## 中文

Neural Tidepool 是一个浏览器里的计算神经科学实验室。在**实验一：单神经元**中，你可以给漏积分发放（LIF）神经元施加电流，用示波器测量放电，再和理论结果比较。

实验室提供六种输入波形，以及放电阈值、不应期等引导实验。实验笔记本可以记录和恢复每次运行。浏览器提供事件驱动积分和前向欧拉法供比较，独立的 Python 实现可以复现保存的实验。测试会比较两个实现的结果，并用解析结果检验数值计算。

## Run locally / 本地运行

From the repository root, serve `docs/` and open `http://localhost:8000/lab1.html`.

在仓库根目录运行以下命令，然后访问 `http://localhost:8000/lab1.html`。

```sh
python -m http.server --directory docs 8000
```

### Reproduce and test / 复现与测试

Export an experiment JSON from the lab. Install NumPy to replay it and Node.js to run the JavaScript and cross-language checks.

从实验室导出 JSON 文件。复现实验需要 NumPy，JavaScript 测试和跨语言校验需要 Node.js。

```sh
python -m pip install numpy
python reproduce.py path/to/experiment.json
python -m unittest discover -s tests -v
node --test tests/js/*.test.js
```

### Streamlit edition / Streamlit 版本

```sh
python -m pip install -r requirements.txt
streamlit run app.py
```

[MIT License / 许可证](LICENSE) · [Citation / 引用](CITATION.cff) · [References / 参考资料](https://yunmo0121.github.io/Neural-Tidepool/methods.html#references)

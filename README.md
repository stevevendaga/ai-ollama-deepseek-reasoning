# Local AI reasoning with DeepSeek R1

A compact Ollama client runs the distilled 1.5B DeepSeek model on a local machine.

[Read the notebook](main.ipynb)

## Try it

Ask how many minutes remain between 14:35 and 16:10. Check the final answer against 95 minutes.

## Setup

Start Ollama and run `ollama pull deepseek-r1:1.5b`. The client expects port 11434.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

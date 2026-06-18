# k8s-agent-sandbox support

How to set up environment and run aider with k8s-agent-sandbox support. 

You can set up a test environment in a KinD cluster. Here is [an example](https://github.com/kubernetes-sigs/agent-sandbox/tree/main/examples/python-runtime-sandbox).

Follow these steps to install the requirements:

```bash
python -m venv venv_aider
. venv_aider/bin/activate

pip install -e .
pip install -r requirements/requirements-dev.txt

pip install k8s_agent_sandbox
```

Run the aider:
```bash
export OPENAI_API_KEY=sk-***
python -m aider --model o3-mini --api-key openai=$OPENAI_API_KEY --k8s-sandbox
```

In the terminal you can ask something like `what is OS specification of my k8s-agent-sandbox?`.

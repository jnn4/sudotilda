# Steps on running this locally

1. Install uv
2. Run `uv venv`. This will create the virutal environment
3. Run `source .venv/bin/activate`. Now you will be in the venv
4. Run `uv sync`. This will install the necessary packages
5. Run `uvicorn main:app --reload`. You should see that the server is running on 127.0.0.1:8000

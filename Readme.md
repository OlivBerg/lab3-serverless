# Lab 3 Serverless

## Setup

1. Install Azure Functions Core Tools v4 and Python 3.12+.

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `local.settings.json` file:

   ```json
   {
     "IsEncrypted": false,
     "Values": {
       "AzureWebJobsStorage": "",
       "FUNCTIONS_WORKER_RUNTIME": "python"
     }
   }
   ```

5. Start the function app:
   ```bash
   func start
   ```

The API will be available at `http://localhost:7071/api`. Use the `test-function.http` file with the VS Code REST Client extension to send test requests.

## Youtube

[youtube](https://youtu.be/o8j111-16lc)

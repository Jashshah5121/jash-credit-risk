# Lauki Finance Credit Risk Modelling

**Presented by Jash**

This Streamlit interview demo estimates a borrower's probability of default, credit score, and risk rating from sample borrower and loan details. Enter a profile and select **Calculate Risk** to see the model output.

## Run locally

From the repository root, use Python 3.12 to install the dependencies and start the app.

```sh
python -m pip install -r requirements.txt
python -m streamlit run main.py
```

`prediction_helper.py` loads the trained model and scaler from `artifacts/model_data.joblib`. The analysis and training notebook is in `Notebook/`.

## Deploy on Streamlit Community Cloud

Create a new app from this demo repository and branch, set the main file path to `main.py`, and select Python 3.12. [Streamlit deployment guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy)

## Project source

This interview demo adapts the original project's app and README presentation. The project originated in the Codebasics ML course. [Original credit risk modelling repository](https://github.com/soham-2135/ml-project-credit-risk-model) · [License](LICENSE)

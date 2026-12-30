# Polymarket Market Monitoring and Price Alerts

A small Python toolkit for retrieving Polymarket market information, monitoring outcome-token prices and triggering an email notification when a configured price threshold is reached.

## Components

- **`get_token_id.py`**: retrieves a market's YES outcome token ID from its Polymarket market slug using the Gamma API.
- **`Price_Alert.py`**: polls the Polymarket CLOB midpoint endpoint and checks whether a token price has moved above or below a user-defined threshold. When triggered, the example callback looks up the market question and sends an email.
- **`AutoEmail.py`**: contains the email-sending helper used by the alert callback.
- **`Polymarket.ipynb`**: supporting notebook for exploring the Polymarket workflow.

## Technology

- Python
- Requests
- Polymarket Gamma API and CLOB API
- `py-clob-client`
- Python email/SMTP libraries
- Jupyter Notebook

## General workflow

1. Identify a market using its slug.
2. Retrieve the outcome token ID.
3. Set a target price, direction (`above` or `below`) and polling interval.
4. Run the monitor and receive a notification if the threshold is reached.

The monitor checks a market price; it does not itself implement a trading strategy or guarantee execution at the observed price.

## Important security warning

**Do not run or deploy the email helper in its current form.** The existing source contains hard-coded email account credentials. Revoke or rotate any credential that has been committed, and replace hard-coded secrets with environment variables or a secrets manager before using the project. The source code has intentionally not been changed as part of this documentation update.

## Dependencies and setup

Install the relevant packages in an isolated Python environment. The scripts import `requests` and `py-clob-client`; the alert script also imports the notebook helper through `ipynb`. Check the imports and notebook setup in the repository before running, as this repository does not currently include a pinned dependency file.

## Configuration

The example token ID, threshold and polling interval are set in the `if __name__ == "__main__"` block of `Price_Alert.py`. Review and configure these values before use.

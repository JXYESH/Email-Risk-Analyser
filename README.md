# Email Risk Analyzer

## Description
Email Risk Analyzer is a simple Python program that analyzes email content and identifies potentially unsafe or phishing emails. It checks for suspicious patterns such as urgent requests, sensitive information prompts, threatening language, and links, then assigns a risk level.

## Features
- Detects urgent words (ex: "urgent", "verify", "immediately")
- Detects requests for sensitive information (ex: password, OTP, PIN)
- Detects threatening language (ex: suspended, blocked)
- Detects links in the email
- Calculates risk score
- Classifies emails as **Low**, **Medium**, or **High** risk

## Run the program:

```bash
python email_risk_analyzer.py
```

## Example

### Input

```
Dear Customer,

Your account has been suspended.
Please verify your password immediately.

Click here:
http://fakebank.com
```

### Output

```
------ Analysis Result ------
Risk Score: 100
Risk Level: HIGH
Warning: This email may be a phishing attempt.
```

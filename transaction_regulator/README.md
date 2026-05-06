````markdown name=README.md
# Bank Transaction Regulator - Compliance System

A Python-based prototype compliance system for validating and regulating bank transactions with comprehensive audit trails and compliance reporting.

## 🎯 Overview

The Bank Transaction Regulator is designed to:
- ✅ Validate all financial transactions in real-time
- ✅ Detect suspicious patterns and anomalies
- ✅ Generate compliance and AML reports
- ✅ Maintain complete audit trails
- ✅ Enforce regulatory limits and rules

## 📋 Compliance Rules

The system enforces **8 compliance rules**:

1. **Single Transaction Limit**: Maximum $100,000 per transaction
2. **Daily Limit**: Maximum $500,000 per day per account
3. **Monthly Limit**: Maximum $2,000,000 per month per account
4. **Velocity Check**: Maximum 10 transactions per hour
5. **AML/KYC Detection**: Flags structuring patterns (multiple <$10k transactions)
6. **Blacklist Check**: Blocks blacklisted accounts
7. **Duplicate Detection**: Prevents duplicate transactions within 5 minutes
8. **Anomaly Detection**: Uses Z-score to detect statistical outliers

## 🏗️ Architecture

### Components

```
transaction_regulator/
├── models.py                    # Database models (SQLAlchemy)
├── compliance_engine.py         # Core validation engine
├── compliance_reporter.py       # Reporting & analytics
├── app.py                       # Flask REST API
├── test_regulator.py           # Unit tests
├── requirements.txt            # Dependencies
└── README.md                   # This file
```

### Database Schema

- **transactions**: All transaction records
- **compliance_rules**: Configurable compliance rules
- **audit_logs**: Audit trail for all actions
- **blacklist**: Blacklisted accounts
- **compliance_reports**: Generated reports

## 🚀 Quick Start

### Installation

```bash
# Clone/download the project
cd transaction_regulator

# Install dependencies
pip install -r requirements.txt
```

### Run the Server

```bash
python app.py
```

Server runs on `http://localhost:5000`

### Test with cURL

#### 1. Create a Transaction

```bash
curl -X POST http://localhost:5000/api/transactions \
  -H "Content-Type: application/json" \
  -d '{
    "sender_account": "ACC001",
    "recipient_account": "ACC002",
    "amount": 5000
  }'
```

Response:
```json
{
  "transaction_id": 1,
  "status": "approved",
  "risk_score": 0.0,
  "violations": [],
  "requires_review": false
}
```

#### 2. Get Daily Report

```bash
curl http://localhost:5000/api/reports/daily
```

#### 3. Get AML Report

```bash
curl http://localhost:5000/api/reports/aml?days=7
```

#### 4. Add Account to Blacklist

```bash
curl -X POST http://localhost:5000/api/blacklist \
  -H "Content-Type: application/json" \
  -d '{
    "account": "FRAUD_ACC",
    "reason": "Suspected fraud activity"
  }'
```

## 📊 API Endpoints

### Transactions

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/transactions` | Create and validate new transaction |
| GET | `/api/transactions/<id>` | Get transaction details |
| GET | `/api/transactions` | List all transactions |

### Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reports/daily` | Daily compliance report |
| GET | `/api/reports/weekly` | Weekly trend analysis |
| GET | `/api/reports/aml` | AML report |
| GET | `/api/reports/rejected` | Rejected transactions analysis |
| GET | `/api/reports/audit/<txn_id>` | Audit trail for transaction |

### Blacklist

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/blacklist` | Add account to blacklist |

### Data Export

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/export/csv` | Export to CSV |
| GET | `/api/export/json` | Export to JSON |

### System

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |

## 📈 Report Types

### 1. Daily Report
Shows transaction statistics for a specific day:
- Total transactions processed
- Approved/rejected counts
- Total amount processed
- Average transaction size
- Average risk score
- High-risk transaction count

### 2. Weekly Report
Trend analysis over 7 days:
- Daily breakdown
- Total transactions
- Total amounts
- Rejection rates
- Daily comparison

### 3. AML Report
Anti-Money Laundering analysis:
- Suspicious accounts list
- High-risk transactions
- Transaction counts per account
- Patterns and anomalies

### 4. Audit Trail
Complete transaction history:
- Transaction details
- All actions taken
- Timestamps
- Compliance checks performed

### 5. Rejected Transactions
Analysis of rejected transactions:
- Rejection reasons
- Frequency of each reason
- Top violations
- Rejection rate

## 🧪 Testing

Run unit tests:

```bash
pytest test_regulator.py -v
```

Tests cover:
- Single transaction limits
- Daily/monthly limits
- Blacklist detection
- Duplicate detection
- Velocity checking
- Structuring detection
- Report generation

## 📊 Risk Scoring

Each transaction receives a risk score (0.0 to 1.0):

- **0.0 - 0.3**: Low risk ✅
- **0.3 - 0.7**: Medium risk ⚠️ (requires review)
- **0.7 - 1.0**: High risk ❌ (typically rejected)

Risk scores accumulate based on violations:
- Single limit exceeded: +0.3
- Daily limit exceeded: +0.25
- Monthly limit exceeded: +0.25
- Velocity exceeded: +0.2
- Structuring detected: +0.35
- Blacklisted account: +0.5
- Duplicate detected: +0.15
- Anomaly detected: +0.2

## 🔒 Security Considerations

For production use, implement:

- **Authentication**: API key or OAuth2
- **HTTPS**: Encrypt all communications
- **Database**: Use PostgreSQL instead of SQLite
- **Logging**: Centralized logging (ELK, CloudWatch)
- **Alerting**: Real-time alerts for high-risk transactions
- **Rate Limiting**: API rate limiting
- **Input Validation**: Comprehensive validation on all inputs
- **Encryption**: Encrypt sensitive data at rest

## 🛠️ Configuration

Edit `compliance_engine.py` to adjust limits:

```python
self.risk_thresholds = {
    'single_limit': 100000,        # $100,000
    'daily_limit': 500000,         # $500,000
    'monthly_limit': 2000000,      # $2,000,000
    'velocity_limit': 10,          # transactions/hour
    'anomaly_zscore': 2.5          # standard deviations
}
```

## 📝 Example Workflow

1. **Transaction Submitted**
   ```
   POST /api/transactions with sender, recipient, amount
   ```

2. **Compliance Engine Validates**
   ```
   - Checks all 8 rules
   - Calculates risk score
   - Determines approval/rejection
   ```

3. **Transaction Recorded**
   ```
   - Stored in database
   - Audit log created
   - Status set (approved/rejected)
   ```

4. **Reports Generated**
   ```
   - Daily reports
   - AML reports
   - Audit trails
   - Trend analysis
   ```

## 🚀 Future Enhancements

- [ ] Machine learning anomaly detection
- [ ] Real-time dashboards (Grafana)
- [ ] Webhook notifications for high-risk transactions
- [ ] Integration with banking APIs
- [ ] Regulatory compliance templates (GDPR, CCPA)
- [ ] Multi-currency support
- [ ] Blockchain audit trail

## 📚 References

- AML Best Practices: https://www.amlsupport.com/
- KYC Guidelines: https://www.kyc.com/
- Basel III Compliance: https://www.bis.org/

## 📄 License

MIT License - Feel free to use and modify

## 👨‍💻 Support

For questions or issues, create an issue in the repository.

---

**Version**: 1.0.0  
**Last Updated**: 2026-05-06  
**Status**: Prototype / Development
````

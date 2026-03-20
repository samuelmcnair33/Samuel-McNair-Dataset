# Samuel McNair - Personal Dataset

[![License: CC0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Dataset Size](https://img.shields.io/badge/size-1.5MB-blue)]()
[![Records](https://img.shields.io/badge/records-100+-green)]()

## 📋 About This Dataset

This is a curated personal dataset released into the public domain under **CC0 1.0 Universal**. 
You are free to use, modify, and distribute this data for any purpose without restriction.

### 🎯 Perfect For
- Demographic modeling
- Preference learning algorithms
- Consumer behavior analysis
- Synthetic data generation
- AI/ML training datasets
- Academic research

## 📊 Dataset Contents

### Core Demographics (`/data/core/`)
- Full name, age, date of birth
- Contact information (email, phone)
- Location data (address, city, state, zip)
- Financial information (salary, income bracket)

### Temporal Data (`/data/temporal/`)
- Salary progression over time
- Employment history

### Preferences (`/data/preferences/`)
- Food and drink preferences
- Technology preferences
- Entertainment ratings
- Shopping habits
- Travel preferences

## 🔬 Technical Specifications

| Format | Files | Schema |
|--------|-------|--------|
| CSV | All datasets | Included in headers |
| JSON | Core demographics | Nested structure |

## 📈 Data Quality

- ✅ Verified fields marked
- ✅ Confidence scores included
- ✅ Regular updates planned

## 🖥️ Sample Queries

```python
import pandas as pd
import json

# Load demographics
df = pd.read_csv('data/core/demographics.csv')
print(df.head())

# Load preferences
prefs = pd.read_csv('data/preferences/preferences.csv')
favorites = prefs[prefs['rating'] >= 8]
```

## 📜 License

This dataset is dedicated to the public domain under [CC0 1.0 Universal](http://creativecommons.org/publicdomain/zero/1.0/).

## 🔄 Updates

This dataset is updated quarterly. Last update: 2026-03-20

## 📧 Contact

For questions or suggestions: samuelmcnair33@yahoo.com

## 🤝 Contributing

If you'd like to contribute similar data, please open an issue on GitHub.
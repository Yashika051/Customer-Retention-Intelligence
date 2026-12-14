# Data Understanding & Quality Assessment

## 1. Demographics Table

- Total records: 7,043
- Total columns: 9
- Customer identifier: Customer ID
- Contains demographic information such as age, gender,
  marital status and dependents.
- Initial observation: Count appears to be 1 in the
  first 20 records. Full validation pending.


## 2. Location Table

- Total records: 7,043
- Total columns: 10
- Potential primary key: Location ID
- Customer identifier: Customer ID
- Contains geographical information including country,
  state, city, ZIP code, latitude and longitude.
- Initial observation: All displayed records belong to
  California, United States.
- Full uniqueness and consistency validation pending.


## 3. Population Table

- Total records: 1,671
- Total columns: 3
- Potential primary key: ID
- Potential relationship key: Zip Code
- Contains population figures associated with geographical ZIP codes.
- Initial observation: Population values contain comma separators.
- Full uniqueness and numeric-format validation pending.


## 4. Services Table

- Total records: 7,043
- Total columns: 32
- Potential primary key: Service ID
- Customer identifier: Customer ID
- Contains customer subscriptions, tenure, referrals,
  internet and phone services, contracts and financial information.
- Initial observation: Quarter is Q3 in the displayed records.
- Financial columns contain decimal values.
- Full uniqueness, consistency and numeric validation pending.

## 5. Status Table

- Total records: 7,043
- Total columns: 12
- Potential primary key: Status ID
- Customer identifier: Customer ID
- Contains customer status, churn indicators, satisfaction
  scores, churn reasons and customer lifetime value estimates.
- Initial observation: Churn Label and Churn Value both
  represent churn information.
- Churn Score and CLTV are provided by the original dataset.
- Full uniqueness, consistency and value validation pending.
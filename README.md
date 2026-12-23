import pandas as pd

val_results = pd.DataFrame([
    {
        'test_id': 'T01',
        'test_case': 'Normal input',
        'expected': 'Validation passes (0 missing values, 0 constraint errors)',
        'observed': 'Pass=True; 160 rows, 6 cols, 0 nulls, 0 errors',
        'pass_fail': 'PASS',
        'evidence': 'clean_customer_history.csv generated (160 rows, 9 cols)'
    },
    {
        'test_id': 'T02',
        'test_case': 'Missing or empty input',
        'expected': 'Pipeline flags missing value instead of silently replacing it',
        'observed': "Pass=False; missing value detected in 'monthly_charge'",
        'pass_fail': 'PASS',
        'evidence': 'Synthetic row 0 monthly_charge=NaN detected'
    },
    {
        'test_id': 'T03',
        'test_case': 'Constraint violation',
        'expected': 'Pipeline rejects negative tenure_months',
        'observed': 'Pass=False; negative tenure_months detected',
        'pass_fail': 'PASS',
        'evidence': 'Synthetic row 0 tenure_months=-5 caught'
    }
])

val_results.to_csv('validation_results.csv', index=False)
print("Done! validation_results.csv saved successfully.")

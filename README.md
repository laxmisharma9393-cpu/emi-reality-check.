# emi-reality-check.

An EMI awareness calculator that helps users estimate monthly instalments, total interest and repayment costs. It promotes responsible borrowing and helps consumers understand the true cost of credit before making a purchase.

## Key Features

- Calculates monthly EMI from the loan or purchase amount, annual interest rate and tenure.
- Shows total interest payable, total repayment cost including any processing fee, and the extra cost compared with paying the purchase amount upfront.
- Supports 0% interest and an optional processing fee.
- Provides a mobile-friendly interface with clear validation for missing or invalid values.
- Includes a short credit-awareness note about the trade-off between tenure and total interest.

## EMI Formula & Assumptions

The calculator uses the standard fixed-payment, reducing-balance EMI formula:

```text
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)
```

Here, `P` is the loan amount, `r` is the monthly interest rate (`annual rate ÷ 12 ÷ 100`), and `n` is the tenure in months. For a 0% interest rate, the calculator uses `EMI = P ÷ n`.

This is a reducing-balance estimate: interest is calculated on the outstanding principal as it is repaid. It is not a flat-rate calculation, where interest is instead based on the original principal throughout the tenure and may result in a different EMI and total cost. The processing fee is optional, assumed to be a one-time charge, and added to total repayment cost; it is not included in the EMI or total interest. Extra cost over upfront payment is total repayment cost minus the entered loan/purchase amount.

Results are estimates. Lender rounding, compounding conventions, taxes, insurance and other charges may change the actual amount due. Review the lender's terms and repayment schedule before borrowing.

## How to Run / Live Demo

Open `index.html` in a modern web browser. No installation, build step or external dependency is required.

Live demo: _[Add the deployed URL here]_

Profit and Loss is tracked using total account value minus deposit and withdrawals.
Sometimes the deposit/withdrawal is not taken into account of total account value at the date of the deposit/withdrawals (delay of 1 day).
This cause an incorrect spike in the profit/loss graph due to the delay, but it seems it doesn't really matter in the grand scheme of things.

Account value are fetched directly from the EquitySummaryByReportDateInBase report.

Future profit and loss is calculated by summing up all cash flow in StatementOfFundsLine.

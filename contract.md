# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

All twelve fields are **required** (`"required": true` in `given/signature.json`), each of type `double`, sent in this order:

| # | Field | Required |
|---|---|---|
| 1 | `filing_status` | yes |
| 2 | `wages_amt` | yes |
| 3 | `taxable_interest_amt` | yes |
| 4 | `other_income_amt` | yes |
| 5 | `total_income` | yes |
| 6 | `agi_amt` | yes |
| 7 | `deduction_amt` | yes |
| 8 | `deduction_missing` | yes |
| 9 | `total_tax_amt` | yes |
| 10 | `withholding_amt` | yes |
| 11 | `tax_to_agi` | yes |
| 12 | `deduction_to_agi` | yes |

How they are sent: a POST to the endpoint's `/invocations` address with the body `{"dataframe_split": {"columns": [the twelve fields above], "data": [[one return's twelve values]]}}`, the header `Authorization: Bearer <token>` (the token is read from the secret `course-week-05`, key `endpoint-token`, never written in a file), and a timeout of 30 seconds (`TIMEOUT_SECONDS`).

## Back on success

Status code **200**. The response body is JSON and the score is the first value under `predictions` (`r.json()["predictions"][0]`): `"yes"` or `"no"`. `get_score` returns that value. The score is a relative risk indicator for training, never a finding about a taxpayer.

## Back on failure

`get_score` returns the constant `NO_SCORE`, the string **"no score now"**, in each of these cases, and never raises or hangs the case page:

| Case | Status code | Returns |
|---|---|---|
| The call is refused (wrong or missing token, no permission) | 401 or 403 | "no score now" |
| A bad request (for example a required field left out) | 400 (or another non-200 status) | "no score now" |
| No answer in time (longer than `TIMEOUT_SECONDS`, 30 seconds) | none: `requests.exceptions.Timeout` is raised and caught | "no score now" |

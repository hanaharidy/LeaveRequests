# LeaveRequests

This robot reads the weekly leave requests from Data/LeaveRequests.xlsx, decides each one, saves the result and sends HR one summary email. It is built on the UiPath REFramework.

## Before you run
- Create a credential asset in Orchestrator with the sender email and its app password. The asset name and folder are set in Data/Config.json.
- Check the mail server settings in Data/Config.json. If MailTo is empty, the summary goes to the sender account.

## How it works
1. It copies the input file to Data/Output/LeaveResults.xlsx. The input file is never changed.
2. It takes one request at a time and sets the status: Approved, Rejected: not enough balance, or Needs fixing.
3. It saves the result and reads it back before the next request.
4. At the end it sends the summary with the results file attached.

## Errors
- A wrong form is a business exception and is not retried.
- An unexpected error is tried twice, then the request is marked Failed.
- If two requests in a row fail, the run stops as failed.
- If reading, saving or sending the email fails, the run ends as failed.

## Test
Run Tests/TestDecideLeaveRequest.xaml from Test Explorer. It has six cases.
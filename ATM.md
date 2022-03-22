Overview:
ATM machines work 24×7 and its related to money. We need to test it for accuracy, reliability, and performance. Here we will list most of the test scenarios of ATM by covering major aspects of the ATM machine. Following are the test cases for ATM Machine. The list consists of both Positive and Negative test scenarios.

Test Strategy:
QA Entry Criteria:
- QA will be sharing a Code Drop Template with dev to share details of the feature/ Link
- Unit test report should be shared by DEV with greater than 90% pass percentage
- Sing-off on test cases by stake holders

QA Exit Criteria:
- Functional Blockers are resolved and regressed
- All defects opened should be fixed and closed
- No bugs should remain marked QA BLOCKER or LAUNCH BLOCKER
- All E2E test cases are executed by QA team and signed off
- All stake holders signed off the E2E test scenarios

Test Cases – Functional Testing:
1. To verify that when the card is inserted in ATM, the pin should be asked from the user.
2. To verify that the error message should be displayed when inserting a card incorrectly.
3. To verify that the error message should be displayed when inserting an invalid card (Expired Card).
4. To verify that when the user enters an incorrect pin for a particular number of times, the card should be blocked or not.
5. To verify that PIN is encrypted or not.
6. To verify that when the user enters the correct pin, the user should be able to see details on the ATM screen.
7. To verify that the user should be allowed only one cash withdrawal transaction per PIN request.
8. To verify that the ATM machine asks for the amount to withdraw to the user.
9. To verify that the machine should log out after the user’s successful withdrawal.
10. To verify that the error message is displayed or not when the user enters the amount greater than the daily withdrawal limit.
11. To verify that the message should be displayed when there is no money in the ATM.
12. To verify the cash withdrawal functionality by entering an invalid amount such as below 100.
13. To verify that the error message should be displayed when amounts are not in the round off digits.
14. To verify the language selection functionality in ATM.
15. To verify that if the user enters a valid amount, the exact amount of cash should be dispensed from the ATM machine.
16. To verify the functionality of all the buttons on the keypad.
17. To verify that the time for each transaction.
18. To verify that the time for the system to log out the user.
19. To verify that the user is able to use the card of other banks on the ATM or not.
20. To verify that message is displayed or not when the cash in ATM is over.
21. To verify that the correct message should be displayed after the transaction.
22. To verify that the error message is displayed or not when the entered amount is greater than the account balance.
23. To verify that the session is a timeout when no activity is performed for a particular time on ATM.
24. To verify that maximum limit for per day transaction.


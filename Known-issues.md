### Known issues.
1. Some users from time to times get Error 56 – LabVIEW: The network operation exceeded the user-specified or system time limit.

**Solution:** Create error hadling structure that will resend the request several (3-5) times in case of such error.
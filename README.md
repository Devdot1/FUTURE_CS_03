# API Security Assessment – JSONPlaceholder

## Future Interns Cyber Security Internship – Task 3

### Project Overview

This project presents an API Security Assessment conducted on the JSONPlaceholder REST API as part of the Future Interns Cyber Security Internship Task 3.

The assessment focuses on evaluating the security posture of the API using safe, read-only testing techniques. The API was analyzed for HTTPS implementation, authentication mechanisms, exposed data, HTTP request/response behavior, security headers, and error handling.

---

## Objectives

- Analyze public REST API endpoints
- Verify HTTPS implementation
- Check authentication requirements
- Review exposed data
- Inspect HTTP request and response headers
- Evaluate error handling
- Identify security observations
- Recommend improvements

---

## API Information

**API Name:** JSONPlaceholder

**Base URL:** https://jsonplaceholder.typicode.com

### Endpoints Tested

- GET /posts
- GET /users
- GET /abcd (Invalid Endpoint)

---

## Tools Used

- Microsoft Edge Browser
- Browser Developer Tools (Network Tab)
- JSONPlaceholder REST API

---

## Security Assessment Summary

| Security Check | Observation | Risk |
|----------------|------------|------|
| HTTPS | Enabled | Low |
| Authentication | Not Required | Medium |
| Data Exposure | Sample Data Only | Low |
| Error Handling | Secure | Low |
| Security Headers | Partial | Medium |

---

## Key Findings

- HTTPS is enabled for secure communication.
- The API is publicly accessible without authentication.
- No passwords, API keys, or authentication tokens are exposed.
- Invalid endpoint testing did not reveal internal server information.
- Some advanced HTTP security headers were not observed.

---

## Recommendations

- Implement JWT or OAuth authentication for production APIs.
- Configure additional HTTP security headers.
- Apply API rate limiting.
- Restrict unnecessary public endpoints.
- Conduct periodic API security assessments.

---

## Repository Contents

```
README.md
API_Security_Assessment_Report.pdf
LICENSE
Screenshots/
```

---

## Internship

Future Interns – Cyber Security Internship

Task 3 – API Security Assessment

---

## Author

**Devkiran Anilkumar**

Final Year B.Tech CSE (Cyber Security)

SRM Institute of Science and Technology

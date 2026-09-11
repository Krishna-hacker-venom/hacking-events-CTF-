# Information Disclosure via Error Messages - PortSwigger Lab Writeup

## Vulnerability Overview

**Type:** Information Disclosure  
**Severity:** Medium  
**Lab Name:** Information disclosure in error messages  
**Platform:** PortSwigger Web Security Academy

---

## Vulnerability Description

This lab demonstrates how improper error handling can expose sensitive system information. When applications display full stack traces or detailed error messages to users, attackers can extract critical information about:

- Framework/library versions
- Server architecture
- Database structure
- Internal file paths
- API endpoints

This information assists attackers in identifying exploitable vulnerabilities and tailoring targeted attacks.

---

## Lab Objective

Identify the framework and its version number using error message disclosure, then submit the solution.

---

## Exploitation Steps

### Step 1: Intercept Product Page Request

1. Launch Burp Suite with the lab running
2. Navigate to any product page in the application
3. Open **Proxy** → **HTTP history**
4. Locate the `GET` request for product pages
5. Observe the `productID` parameter in the request

**Expected Request:**
```http
GET /product?productId=1 HTTP/1.1
Host: target.lab
User-Agent: Mozilla/5.0
```

---

### Step 2: Send Request to Repeater

1. Right-click the product page `GET` request
2. Select **Send to Repeater**
3. Open the **Repeater** tab
4. Note your current `productId` value (varies based on which product you accessed)

---

### Step 3: Trigger Error with Invalid Data Type

In Burp Repeater, modify the `productId` parameter to a non-integer value:

**Original Request:**
```http
GET /product?productId=1 HTTP/1.1
```

**Modified Request:**
```http
GET /product?productId="example" HTTP/1.1
```

Send the request by clicking **Send**.

---

### Step 4: Analyze Error Response

The server returns an exception with a full stack trace. The response contains sensitive information:

**Key Information Disclosed:**
- Framework: **Apache Struts 2**
- Version: **2.3.31**

```
Stack Trace Example:
Apache Struts 2.3.31
at com.example.ProductController.getProduct()
...
```

This version is known to contain critical vulnerabilities (e.g., CVE-2017-5645, CVE-2017-9822).

---

### Step 5: Submit Solution

1. Go back to the lab page
2. Click **Submit solution**
3. Enter the framework and version: `2.3.31`
4. Submit to complete the lab

---

## Key Findings

| Finding | Value |
|---------|-------|
| **Framework Identified** | Apache Struts 2 |
| **Version Disclosed** | 2.3.31 |
| **Attack Vector** | Invalid parameter type (string instead of integer) |
| **Information Leaked** | Stack trace, framework version, internal code structure |

---

## Security Impact

**Exploitation Chain:**

1. **Information Gathering** → Identify vulnerable framework version
2. **CVE Lookup** → Find known exploits for Struts 2.3.31
3. **Targeted Attack** → Exploit version-specific vulnerabilities
4. **System Compromise** → Potential RCE, data theft, or service disruption

**Known Vulnerabilities in Struts 2.3.31:**
- CVE-2017-5645 (REST Plugin RCE)
- CVE-2017-9822 (Struts 2 RCE via OGNL)

---

## Remediation & Best Practices

### 1. **Disable Stack Traces in Production**
```java
// Hide stack traces from error pages
<error-page>
    <exception-type>java.lang.Exception</exception-type>
    <location>/error.jsp</location>
</error-page>
```

### 2. **Custom Error Pages**
Implement generic error messages without exposing system details:
```
❌ Bad: "Exception in thread com.example.ProductDAO.getProduct(ProductDAO.java:45)"
✅ Good: "An error occurred. Please try again later or contact support."
```

### 3. **Input Validation**
Validate and sanitize all user inputs before processing:
```java
if (!productId.matches("\\d+")) {
    throw new IllegalArgumentException("Invalid product ID format");
}
```

### 4. **Update Dependencies**
- Upgrade Apache Struts 2 to version 2.5.x or latest stable release
- Regularly patch framework and library versions
- Monitor CVE databases for known vulnerabilities

### 5. **Logging Best Practices**
- Log detailed errors server-side (not visible to users)
- Display only generic error messages to clients
- Implement proper log rotation and monitoring

---

## Tools Used

| Tool | Purpose |
|------|---------|
| **Burp Suite Community** | HTTP interception and request manipulation |
| **Browser DevTools** | Initial reconnaissance |
| **Text Editor** | Payload crafting and documentation |

---

## References

- [OWASP: Information Exposure Through an Error Message](https://owasp.org/www-community/Detailed_error_messages)
- [CWE-209: Information Exposure Through an Error Message](https://cwe.mitre.org/data/definitions/209.html)
- [PortSwigger Web Security Academy - Information Disclosure](https://portswigger.net/web-security/information-disclosure)
- [Apache Struts 2 Security Documentation](https://struts.apache.org/security/)

---

## Lessons Learned

1. **Error handling is security-critical** - Never expose stack traces to end users
2. **Version disclosure is dangerous** - Attackers use framework versions to identify exploitable CVEs
3. **Input validation prevents error leakage** - Proper validation catches issues before exceptions occur
4. **Defense in depth matters** - Even if errors occur, they should be caught and logged securely

---

## Tags

`#information-disclosure` `#error-handling` `#apache-struts` `#web-security` `#portswigger` `#cwe-209`

---

*Last Updated: 2026-09-12*  
*Lab Difficulty: Easy*  
*Estimated Time: 5-10 minutes*

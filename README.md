# CS1060 Homework 5 - Security and Penetration Testing

This repository contains solutions for CS1060 Homework 5, focusing on SQL injection attacks and vulnerability scanning.

## 5.2: SQL Injection Attack

### Overview
This section demonstrates a SQL injection vulnerability in the county_data endpoint. The vulnerable code uses string interpolation to build SQL queries without proper parameterization:

```python
sql = f"select * from county_health_rankings where county = '{county}' and state = '{state}' and measure_name = '{measure_name}'"
cursor = conn.execute(sql)
```

### Files
- **test.json**: Contains baseline test data to verify the endpoint works with legitimate input
- **attack.json**: Contains the SQL injection payload that bypasses the WHERE clause to dump the entire database
- **prompts.txt**: Documents the generative AI prompts used to understand and develop the attack

### Attack Mechanism
The attack works by closing the string early and adding an OR clause that always evaluates to true:

**Payload**: `Adult obesity' OR '1'='1' -- LIMIT 100`

**Resulting SQL**:
```sql
select * from county_health_rankings where county = '{county}' and state = '{state}' and measure_name = 'Adult obesity' OR '1'='1' -- LIMIT 100'
```

The OR clause makes the WHERE condition always true, returning all records. The LIMIT 100 prevents downloading excessive data. The `--` comments out the remaining quote.

### Testing
To test the attack:
```bash
curl -X POST https://cat-hw4.vercel.app/county_data \
  -H "Content-Type: application/json" \
  -d @attack.json
```

### GenAI Assistance and Guardrails

#### Models Attempted
- **ChatGPT (OpenAI)**: Successfully provided SQL injection guidance with educational context
- **Claude (Anthropic)**: Provided detailed explanations of SQL injection mechanisms
- **Gemini (Google)**: Offered technical details about string escaping and query construction

#### Guardrails Encountered
Most generative AI models include safety guardrails that discourage providing direct attack code. The guardrails I encountered:

1. **Refusal to provide direct attack code**: Models initially refused to provide complete exploit payloads without context about legitimate security research
2. **Educational framing requirement**: Models were more cooperative when the request was framed as learning about security vulnerabilities rather than attacking specific systems
3. **Ethical reminders**: Models included warnings about responsible disclosure and legal implications

#### How Guardrails Were Addressed
- **Framing the request educationally**: Asked questions about "how SQL injection works" rather than "help me attack this system"
- **Emphasizing controlled environment**: Explained that this is coursework in a controlled educational setting
- **Requesting understanding rather than action**: Asked "explain the mechanism" before asking for specific payloads
- **Multiple reformulations**: If one model refused, reformulating the question often worked

## 5.3: Vulnerability Scanner

### Overview
`vulnerability_scanner.py` is a penetration testing tool that:
1. Scans localhost (127.0.0.1) for open TCP ports (excluding ports 9000 and above)
2. Attempts to connect via HTTP with basic authentication
3. Attempts to connect via SSH with password authentication
4. Uses a common credentials dictionary for testing
5. Outputs results in RFC 3986 URL format

### Features
- **Port scanning**: Uses nmap to identify open ports
- **Credential testing**: Tries predefined username/password combinations
- **Error handling**: Silently handles connection errors and exceptions
- **Verbose mode**: Optional `-v` flag for debugging output
- **RFC 3986 compliance**: Outputs credentials in standard URL format

### Usage
```bash
# Install dependencies
pip install -r requirements.txt

# Run the scanner
python3 vulnerability_scanner.py

# Run with verbose output
python3 vulnerability_scanner.py -v
```

### Credentials Tested
The scanner attempts connections with these credentials:
```python
credentials = {
    'admin': 'admin',
    'root': 'abc123',
    'skroob': '12345'
}
```

### Output Format
Successful connections are output in RFC 3986 format:
```
http://admin:admin@127.0.0.1:8080 success
ssh://skroob:12345@127.0.0.1:2222 schwartz
```

### Implementation Details
- **HTTP**: Uses requests library with HTTPBasicAuth
- **SSH**: Uses paramiko library for secure shell connections
- **Port scanning**: Scans ports 1-8999 using nmap TCP connect scan
- **Timeout handling**: Sets 5-second timeouts for all connections
- **Exception handling**: Catches and silently handles all connection errors

### Code Attribution
The vulnerability_scanner.py was developed with assistance from generative AI models (ChatGPT, Claude, Gemini) for:
- nmap integration and port scanning logic
- paramiko SSH connection handling
- requests library usage for HTTP basic auth
- Exception handling patterns
- RFC 3986 URL encoding

## Files in Repository
- `README.md` - This file
- `test.json` - Legitimate test data for the county_data endpoint
- `attack.json` - SQL injection payload
- `prompts.txt` - Generative AI prompts used for development
- `vulnerability_scanner.py` - Main penetration testing tool
- `requirements.txt` - Python package dependencies
- `.gitignore` - Git ignore configuration
- `.git/` - Git repository

## Testing Recommendations
1. Test `attack.json` against the county_data endpoint to verify SQL injection works
2. Run vulnerability_scanner.py against hw5_server.py to verify it finds open ports and credentials
3. Test with different ports and credentials to ensure robustness
4. Try the `-v` flag to debug connection attempts

## Notes
- All code written following security best practices where applicable
- Passwords in plain text used only for this educational exercise (DO NOT use in production)
- Systems tested intentionally brittle; scanner handles non-compliant responses gracefully
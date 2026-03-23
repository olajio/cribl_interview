# Cribl Senior Technical Support Engineer - Interview Preparation Guide

---

## SECTION 1: PAST INTERVIEW QUESTIONS (Sourced Online)

These questions have been reported by candidates who interviewed at Cribl.

### Technical Questions

1. **Roman to Integer conversion coding exercise** - Write code to convert Roman numerals to integers
2. **Write a program to hit an endpoint and parse the response** - Demonstrates API interaction skills
3. **Describe an architecture you've designed that successfully handled scaling challenges** - What technologies did you use, and how did it evolve over time?
4. **How would you approach a legacy codebase that requires significant refactoring while maintaining uptime for customers?**
5. **Walk me through a complex software system you've developed or contributed to** - What were the key components and how did they interact?
6. **Explain a situation where you had to troubleshoot a critical production issue** - What steps did you take to resolve it and what was the outcome?
7. **Share your experience with designing APIs** - How do you ensure they are user-friendly, scalable, and maintainable?
8. **Discuss how you would implement a secure authentication system for a web application with sensitive user data**

### Behavioral Questions

9. **Tell me about a time when you led a cross-functional team to deliver a project on a tight deadline** - How did you manage the competing priorities?
10. **Can you explain a time when you had to convey highly technical information to a non-technical audience?** - How did you ensure understanding?
11. **Describe a time where you identified a gap in team skills or knowledge** - How did you address this to enhance overall performance?
12. **When introducing new technology or processes to a team, how do you ensure buy-in and proper training?**
13. **Share a situation where you had to adapt quickly to changes in the market or industry trends** - What actions did you take?
14. **Tell me about a time you had to negotiate terms with a difficult client or partner** - How did you reach an agreement?
15. **How do you stay up-to-date with the latest developments and innovations within your field?**

### Interview Process Notes (from Glassdoor/Blind)

- **Process typically takes 2-3 weeks**
- **Stages:** Recruiter screen → Hiring Manager interview → Take-home assignment (sometimes) → Technical round → Panel interview
- **Take-home assignments** may include complex projects with "why and how" follow-up questions
- **Panel rounds** include technical topics and cultural/behavioral questions
- Cribl uses **pair programming** in some technical interviews - working together on a project with bugs
- They ask **behavioral questions aligned with cultural values** and **hypothetical questions about job situations**

---

## SECTION 2: CRIBL PRODUCT-SPECIFIC QUESTIONS

Since you're applying for a Support Engineer role, expect questions about Cribl's products.

### Cribl Stream Fundamentals

1. **What is Cribl Stream and what problem does it solve?**
   - *Answer framework:* Cribl Stream is a vendor-agnostic observability pipeline that collects, processes, transforms, and routes data from any source to any destination. It helps reduce data volume, enrich data, and optimize observability costs.

2. **Explain the data flow in Cribl Stream**
   - *Answer framework:* Data flows from Sources → Routes → Pipelines (with Functions) → Destinations

3. **What are Routes and why is their order important?**
   - *Answer framework:* Routes determine which Pipeline processes incoming data. Order matters because Cribl evaluates routes top-down, and the first matching route wins.

4. **What are Pipelines and Functions in Cribl Stream?**
   - *Answer framework:* Pipelines contain a sequence of Functions that process data events. Functions are JavaScript code that performs operations like parsing, filtering, masking, enriching, or dropping data.

5. **How would you troubleshoot a Source that's not receiving data?**
   - *Answer framework:* 
     - Check Source status in Monitoring → Data → Sources
     - Verify network connectivity (firewall, ports)
     - Check if backpressure is blocking the Source
     - Review Source configuration and logs
     - Use tcpdump/ngrep to verify data reaching the host

6. **How would you troubleshoot a Destination that's not sending data?**
   - *Answer framework:*
     - Start at the Destination and work upstream
     - Check Destination status and logs
     - Test connectivity with nc/telnet
     - Verify credentials and authentication
     - Check for backpressure issues
     - Review the associated Route and Pipeline

7. **What is Pipeline Profiling and when would you use it?**
   - *Answer framework:* Pipeline Profiling identifies performance issues by providing function-level stats including latency, CPU usage, and memory consumption. Use it to troubleshoot slow pipelines or optimize performance.

8. **What are some common Cribl Stream Functions you might use?**
   - *Answer:* Eval (add/remove fields), Mask (redact PII), Parser, Aggregations, Lookup, Drop, Sample, Regex Extract, Serialize

9. **What is the difference between streaming and non-streaming Destinations?**
   - *Streaming:* Accept events in real-time (Splunk, Syslog, Elasticsearch)
   - *Non-Streaming:* Accept events in batches (S3, Filesystem)

10. **How does Cribl handle backpressure?**
    - *Answer framework:* When a Destination experiences backpressure, Sources may stop sending data if configured to "Block." Persistent Queues can buffer data during backpressure events.

### Cribl Edge Questions

11. **What is Cribl Edge and how does it differ from Cribl Stream?**
    - *Answer framework:* Cribl Edge is an intelligent, vendor-neutral agent for edge-based data collection. It collects logs, metrics, and application data at the source, while Stream is typically deployed centrally for processing and routing.

12. **What data sources can Cribl Edge collect from?**
    - *Answer:* File monitors, Windows Event logs, syslog, metrics, scripts, and more

### Cribl Search Questions

13. **What is Cribl Search?**
    - *Answer:* Cribl Search is a search-in-place solution that allows querying data across multiple destinations without moving it first.

---

## SECTION 3: GENERAL TECHNICAL SUPPORT ENGINEER QUESTIONS

### Troubleshooting Methodology

1. **Walk me through your troubleshooting methodology when a customer reports an issue**
   - *Answer framework:*
     1. Gather information (symptoms, error messages, recent changes)
     2. Reproduce the issue if possible
     3. Isolate the problem (network, application, configuration)
     4. Form hypothesis and test
     5. Implement solution and verify
     6. Document the resolution

2. **A customer says "it's not working." What do you do?**
   - *Answer framework:* Ask clarifying questions: What exactly isn't working? What were you trying to do? When did it last work? What changed? What error messages do you see?

3. **How do you handle a situation where you don't immediately know the answer to a customer's question?**
   - *Answer framework:* Be honest, set expectations for follow-up, research the issue, escalate if needed, and follow through with the customer.

4. **Describe your approach to documenting support cases and creating knowledge base articles**

### Linux Troubleshooting

5. **How do you check what processes are consuming the most CPU/memory on a Linux system?**
   - *Commands:* `top`, `htop`, `ps aux --sort=-%cpu`, `ps aux --sort=-%mem`

6. **How do you check disk usage on a Linux system?**
   - *Commands:* `df -h` (filesystem), `du -sh *` (directory sizes)

7. **How do you find files modified in the last 24 hours?**
   - *Command:* `find /path -mtime -1`

8. **How do you check system logs in Linux?**
   - *Answer:* `tail -f /var/log/syslog`, `journalctl -f`, check `/var/log/messages`, application-specific logs

9. **How do you check if a service is running?**
   - *Commands:* `systemctl status <service>`, `service <service> status`, `ps aux | grep <process>`

10. **How do you restart a service in Linux?**
    - *Commands:* `systemctl restart <service>`, `service <service> restart`

11. **How do you check file permissions and what do they mean?**
    - *Command:* `ls -l`
    - *Answer:* Read (4), Write (2), Execute (1) for Owner, Group, Others

12. **How do you find a specific string in log files?**
    - *Commands:* `grep "error" /var/log/app.log`, `grep -r "pattern" /path/`

13. **How do you monitor a log file in real-time?**
    - *Command:* `tail -f /var/log/app.log`

14. **What is the difference between `kill` and `kill -9`?**
    - *Answer:* `kill` sends SIGTERM (graceful shutdown), `kill -9` sends SIGKILL (forced termination)

### Networking Fundamentals

15. **What is the difference between TCP and UDP?**
    - *TCP:* Connection-oriented, reliable, guarantees delivery, error-checking, slower (HTTP, SSH, SMTP)
    - *UDP:* Connectionless, faster, no guarantee of delivery, used for real-time (DNS, VoIP, streaming)

16. **Explain the TCP three-way handshake**
    - *Answer:* 
      1. Client sends SYN
      2. Server responds with SYN-ACK
      3. Client sends ACK
      Connection established

17. **What port numbers should you know?**
    | Service | Port |
    |---------|------|
    | SSH | 22 |
    | DNS | 53 |
    | HTTP | 80 |
    | HTTPS | 443 |
    | Syslog | 514 |
    | Splunk HEC | 8088 |
    | Elasticsearch | 9200 |
    | Splunk S2S | 9997 |

18. **How many TCP/UDP ports are there?**
    - *Answer:* 65,535 (2^16). Ports below 1024 are privileged.

19. **How do you check what ports are open/listening on a Linux system?**
    - *Commands:* `netstat -tulnp`, `ss -tulnp`, `lsof -i`, `nmap localhost`

20. **How do you test if a remote port is open?**
    - *Commands:* `telnet <host> <port>`, `nc -zv <host> <port>`, `curl -v telnet://<host>:<port>`

21. **How do you troubleshoot network connectivity issues?**
    - *Steps:*
      1. `ping <host>` - Basic connectivity
      2. `traceroute <host>` - Path to destination
      3. `nslookup <domain>` or `dig <domain>` - DNS resolution
      4. `netstat -tulnp` - Local listening ports
      5. Check firewall rules (`iptables -L`, `firewall-cmd --list-all`)

22. **What is DNS and how does it work?**
    - *Answer:* DNS (Domain Name System) translates domain names to IP addresses. Query flow: Local cache → Recursive resolver → Root servers → TLD servers → Authoritative servers

23. **What DNS record types should you know?**
    - A (hostname to IPv4), AAAA (hostname to IPv6), CNAME (alias), MX (mail), PTR (reverse lookup), TXT (text records)

24. **What is the difference between a firewall and a load balancer?**
    - *Firewall:* Controls traffic based on rules (allow/deny)
    - *Load Balancer:* Distributes traffic across multiple servers

25. **Explain the OSI model layers (or TCP/IP model)**
    - *OSI:* Physical, Data Link, Network, Transport, Session, Presentation, Application
    - *TCP/IP:* Network Interface, Internet, Transport, Application

### API & Web Troubleshooting

26. **What HTTP status codes should you know?**
    - 200: Success
    - 301/302: Redirect
    - 400: Bad Request
    - 401: Unauthorized
    - 403: Forbidden
    - 404: Not Found
    - 500: Internal Server Error
    - 502: Bad Gateway
    - 503: Service Unavailable

27. **How do you test an API endpoint?**
    - *Commands:* `curl -X GET https://api.example.com/endpoint`, use Postman, or browser dev tools

28. **What is the difference between GET and POST requests?**
    - *GET:* Retrieve data, parameters in URL, cacheable
    - *POST:* Submit data, parameters in body, not cacheable

29. **How do you troubleshoot SSL/TLS certificate issues?**
    - *Commands:* `openssl s_client -connect host:443`, check certificate expiry, verify chain of trust

### Cloud & Infrastructure

30. **Describe your experience with AWS services**
    - Be prepared to discuss: EC2, S3, VPC, IAM, CloudWatch, Lambda, EKS

31. **How would you troubleshoot a Kubernetes pod that's in CrashLoopBackOff?**
    - *Commands:* `kubectl describe pod <pod>`, `kubectl logs <pod>`, check resource limits, verify image, check readiness/liveness probes

32. **What is the difference between a container and a virtual machine?**
    - *Containers:* Share host OS kernel, lightweight, fast startup
    - *VMs:* Full OS, heavier, better isolation

---

## SECTION 4: BEHAVIORAL & CUSTOMER SERVICE QUESTIONS

1. **Tell me about a time you dealt with a frustrated or angry customer. How did you handle it?**

2. **Describe a situation where you had to explain a complex technical issue to a non-technical customer**

3. **How do you prioritize when you have multiple urgent tickets?**

4. **Tell me about a time you had to escalate an issue to engineering. How did you communicate the problem?**

5. **Describe a time when you went above and beyond for a customer**

6. **How do you handle situations where you disagree with a customer about the root cause of an issue?**

7. **Tell me about a time you had to learn a new technology quickly to help a customer**

8. **How do you stay organized when handling multiple cases simultaneously?**

9. **Describe your experience creating technical documentation or knowledge base articles**

10. **What do you do when you're stuck on a problem and can't find the answer?**

---

## SECTION 5: CRIBL CULTURE FIT QUESTIONS

Cribl values: "Customers First, Always" | "Irreverent, but Serious" | "Curious"

1. **Why do you want to work at Cribl?**
   - *Tips:* Research their products, mention observability pipeline innovation, remote-first culture, growth trajectory

2. **What interests you about the observability/data pipeline space?**

3. **How do you demonstrate curiosity in your work?**

4. **Describe a time when you had to balance being thorough with being efficient**

5. **How do you approach continuous learning and staying current with technology?**

6. **What does "Customers First" mean to you in a support context?**

---

## SECTION 6: QUESTIONS TO ASK THE INTERVIEWER

1. What does a typical day look like for a Senior Technical Support Engineer at Cribl?
2. How is the support team structured? (Tiers, specializations, regions)
3. What tools does the support team use for case management and internal communication?
4. How does the support team collaborate with engineering and product teams?
5. What are the most common types of issues customers face?
6. What does success look like in this role after 90 days? After 1 year?
7. How does Cribl support professional development and certifications?
8. What's the on-call/after-hours support structure?
9. How has the support team evolved as Cribl has grown?
10. What are the biggest challenges facing the support team right now?

---

## PREPARATION TIPS

### Before the Interview

1. **Complete your Cribl Certified User certification** - This will give you hands-on experience and talking points
2. **Use the Cribl Sandbox** (free at cribl.io) to get hands-on experience with Stream
3. **Review Cribl documentation** at docs.cribl.io
4. **Join the Cribl Community Slack** - Great for understanding common customer issues
5. **Watch Cribl University videos** - Free training resources
6. **Understand the competitive landscape** - Splunk, Elastic, Datadog

### Technical Setup for Remote Interview

1. Test your video/audio
2. Have a quiet environment
3. Keep documentation/notes accessible but don't read from them
4. Have examples of past troubleshooting scenarios ready

### Key Themes to Emphasize

Based on your background:
- **Elasticsearch expertise** directly transfers to Cribl (they integrate heavily)
- **Python scripting** for automation and troubleshooting
- **Enterprise support experience** at Elastic and AWS
- **Knowledge base/documentation** contributions
- **Certifications** demonstrate commitment to learning

Good luck with your interview, Ola! 🎯

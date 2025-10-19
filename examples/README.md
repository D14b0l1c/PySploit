# Sample Data Examples

This directory contains sample files and examples demonstrating the Vulnerability Analyzer capabilities.

## [*] Sample Files

### Input Files (`sample_data/`)
- **`nmap_example.xml`** - Example Nmap scan results showing discovered services
- **`sample-nmap-output.xml`** - Additional Nmap scan with different service configurations 
- **`vulnerable_traffic.pcap`** - Network packet capture containing suspicious traffic patterns

### Expected Output Format
Based on the original processing, these files should generate outputs similar to:
- **Service enumeration**: Host IPs, ports, services, versions, and CPE identifiers
- **Vulnerability matching**: CVE IDs, severity levels, and exploit descriptions
- **Traffic analysis**: Network flows, protocols, and threat indicators

## [*] Running the Examples

### 1. Basic Examples
```bash
cd vulnerability-analyzer/
python examples/sample_data_examples.py
```

This demonstrates:
- [+] Database initialization (55,712 vulnerabilities)
- [+] Service vulnerability analysis
- [+] Quick security assessment

### 2. Comprehensive Demo
```bash
python examples/comprehensive_demo.py
```

This provides:
- [+] Advanced Nmap file parsing
- [+] PCAP traffic analysis
- [+] Full security assessment reports
- [+] JSON report generation

### 3. Interactive Usage
```python
import vulnerability_analyzer

# Initialize analyzer
analyzer = vulnerability_analyzer.VulnerabilityAnalyzer()

# Analyze services from Nmap results
services = [
 {'port': 22, 'service': 'ssh', 'product': 'OpenSSH', 'version': '6.2'},
 {'port': 80, 'service': 'http', 'product': 'Apache httpd', 'version': '2.4.16'}
]

results = analyzer.analyze_service_vulnerabilities('192.168.1.10', services)
print(f"Found {results['vulnerabilities_found']} vulnerabilities")
```

## [*] Expected Results

### Sample Service Analysis
When analyzing the services from the sample Nmap files:

```
[+] Analyzed host: 192.168.1.10
 Services checked: 4
 Vulnerabilities found: 15
 Risk score: 7.2/10
 
 Sample vulnerabilities:
 - CVE-2016-0777 (HIGH) affecting ssh
 - CVE-2017-7679 (MEDIUM) affecting http 
 - CVE-2012-2122 (CRITICAL) affecting mysql
```

### Sample Traffic Analysis 
When analyzing the PCAP file:

```
[+] Analyzed PCAP file: vulnerable_traffic.pcap
 Packets processed: 8
 Protocols found: HTTP, DNS, ICMP
 Unique flows: 4
 
 Suspicious patterns: 2
 [!] Threat Score: 8.5/10
 
 Detected Threats:
 - CVE Exploit Attempt (HIGH): CVE-2021-34527 in User-Agent
 - XSS Injection (MEDIUM): Script injection detected
```

## [*] Understanding the Results

### Risk Scoring
- **0-3**: Low risk
- **4-6**: Medium risk 
- **7-8**: High risk
- **9-10**: Critical risk

### Vulnerability Sources
- **ExploitDB**: 46,448 entries - Public exploit database
- **NVD**: 9,191 entries - National Vulnerability Database
- **RouterSploit**: 37 entries - Router-specific vulnerabilities
- **Index**: 36 entries - Additional indexed vulnerabilities

### Detection Capabilities
- [+] CVE vulnerability matching
- [+] Service version analysis
- [+] Network traffic inspection
- [+] Exploit pattern recognition
- [+] Comprehensive risk assessment

## [*] Customization

### Adding Your Own Data
1. Place Nmap XML files in `sample_data/`
2. Add PCAP files for traffic analysis
3. Update the example scripts to reference new files

### Extending Analysis
```python
# Custom service analysis
custom_services = [
 {'port': 443, 'service': 'https', 'product': 'nginx', 'version': '1.18.0'},
 {'port': 5432, 'service': 'postgresql', 'product': 'PostgreSQL', 'version': '13.0'}
]

results = analyzer.analyze_service_vulnerabilities('10.0.0.1', custom_services)
```

### Custom Traffic Patterns
```python
# Custom traffic analysis
traffic_patterns = [
 {
 'src_ip': '10.0.0.100',
 'dst_ip': '10.0.0.1',
 'protocol': 'HTTP',
 'payload': 'Custom suspicious payload here',
 'suspicious_indicators': ['custom_pattern']
 }
]

threat_results = analyzer.analyze_network_traffic(traffic_patterns)
```

## [*] Performance Notes

- **Database Loading**: ~10-15 seconds (55,712 vulnerabilities)
- **Service Analysis**: ~1-3 seconds per host
- **Traffic Analysis**: ~2-5 seconds per PCAP file
- **Memory Usage**: ~200-400MB for full database

## [*] Additional Resources

- **GitHub**: https://github.com/D14b0l1c/vulnerability-analyzer
- **PyPI**: https://pypi.org/project/vulnerability-analyzer/
- **Documentation**: See README.md in project root
- **Issues**: Report bugs via GitHub Issues

## [*] Tips

1. **Large PCAP Files**: Use filters to process specific traffic types
2. **Many Hosts**: Batch process hosts for better performance 
3. **Custom Rules**: Extend the vulnerability matcher for organization-specific threats
4. **Report Generation**: Use the built-in report generators for formal assessments

---

*These sample files demonstrate the real-world capabilities of the Vulnerability Analyzer with actual network data and vulnerability intelligence.*
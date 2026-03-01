# EdgeGuardian - Requirements Document

**Tagline:** On-Device AI Cybersecurity for Students (Optimized for AMD Hardware)

---

## 1. Project Overview

EdgeGuardian is an offline AI-powered cybersecurity engine designed specifically for students. It runs fully on-device with no cloud dependency and is optimized for AMD Ryzen CPUs and Radeon GPUs. The system monitors file behavior in real-time, detects suspicious scripts, flags credential-harvesting behavior, and explains security risks in plain language that students can understand.

---

## 2. Problem Statement

Students face increasing cybersecurity threats including:
- Malicious scripts disguised as homework helpers or study tools
- Credential harvesting attacks targeting educational accounts
- Unsafe browser extensions promising academic shortcuts
- Public WiFi vulnerabilities in campus environments
- Lack of accessible, privacy-respecting security tools

Traditional antivirus solutions are:
- Cloud-dependent (privacy concerns)
- Resource-intensive (slow student laptops)
- Complex (technical jargon)
- Expensive (subscription models)

EdgeGuardian addresses these gaps with an offline, lightweight, student-friendly AI security solution.

---

## 3. Objectives

- Provide real-time, on-device threat detection without cloud dependency
- Deliver security insights in plain language accessible to non-technical users
- Optimize performance for AMD hardware to maximize efficiency
- Maintain student privacy with zero telemetry or data collection
- Enable fast threat analysis with minimal system resource usage
- Empower students with explainable AI security decisions

---

## 4. Target Users

### Primary Users
- **University Students**: Managing coursework, research, and personal data on laptops
- **High School Students**: Learning digital literacy while facing online threats
- **Student Developers**: Running untrusted code and scripts for learning

### Secondary Users
- **Educational Institutions**: Deploying lightweight security on student devices
- **Privacy-Conscious Users**: Seeking offline security solutions
- **AMD Hardware Users**: Leveraging hardware-accelerated AI inference

---

## 5. Functional Requirements

### 5.1 Real-Time Behavioral Monitoring
- Monitor file system operations (create, modify, delete, execute)
- Track process behavior and system calls
- Detect anomalous patterns in real-time
- Log suspicious activities with timestamps
- Provide instant alerts for high-risk behaviors

### 5.2 Script Analysis
- Analyze Python scripts for malicious patterns
- Inspect JavaScript files for obfuscated code
- Scan executables for suspicious behavior signatures
- Detect code injection attempts
- Identify reverse shell patterns
- Flag suspicious network connections in scripts

### 5.3 Credential Harvesting Detection
- Monitor clipboard access patterns
- Detect keylogger-like behavior
- Identify password file access attempts
- Flag suspicious form data collection
- Detect browser credential database access
- Alert on unauthorized credential export attempts

### 5.4 Chrome Extension Monitoring
- Scan installed extensions for excessive permissions
- Detect extensions with data exfiltration capabilities
- Flag extensions requesting sensitive permissions
- Monitor extension network activity
- Identify newly installed high-risk extensions

### 5.5 Unsafe WiFi Detection
- Identify unencrypted WiFi networks
- Detect man-in-the-middle attack indicators
- Flag suspicious network configurations
- Warn about public WiFi risks
- Monitor DNS hijacking attempts

### 5.6 Plain-Language Risk Explanation
- Translate technical threats into student-friendly language
- Provide context-aware explanations
- Suggest actionable remediation steps
- Use visual risk indicators (low/medium/high)
- Include educational tips for prevention

### 5.7 Offline Inference Engine
- Run AI models entirely on-device using ONNX Runtime
- Leverage AMD CPU/GPU acceleration for fast inference
- Support model updates via local file replacement
- Maintain threat detection without internet connectivity
- Cache analysis results for performance optimization

---

## 6. Non-Functional Requirements

### 6.1 Fully Offline Operation
- No cloud API calls or external dependencies
- All AI inference performed locally
- Threat database stored on-device
- No internet connection required for core functionality

### 6.2 Privacy-First Design
- Zero telemetry or usage tracking
- No data collection or transmission
- Local-only threat logs
- No user profiling or behavioral tracking
- Open-source codebase for transparency

### 6.3 Lightweight Footprint
- Total installation size: <500MB
- RAM usage: <200MB during active monitoring
- Minimal CPU overhead: <5% during idle
- Efficient disk I/O operations
- Small AI model sizes optimized for edge deployment

### 6.4 Fast Inference Performance
- Threat analysis response time: <100ms
- Real-time monitoring with <50ms latency
- Script scanning: <500ms for typical files
- Extension analysis: <1 second per extension
- Startup time: <3 seconds

### 6.5 AMD Hardware Optimization
- Native support for AMD Ryzen CPU instructions
- GPU acceleration via AMD ROCm
- Optimized for AMD Radeon compute capabilities
- Efficient memory management for AMD architectures
- Fallback to CPU-only mode if GPU unavailable

### 6.6 Reliability & Stability
- 99.9% uptime during active monitoring
- Graceful degradation on resource constraints
- Automatic recovery from errors
- No system crashes or freezes
- Minimal false positive rate (<5%)

### 6.7 Usability
- Simple installation process (<5 minutes)
- Intuitive dashboard interface
- Clear visual indicators for threat levels
- Minimal user configuration required
- Accessible to non-technical users

---

## 7. Hardware Requirements

### Minimum Requirements
- **CPU**: AMD Ryzen 5 (3rd Gen or newer)
- **RAM**: 8GB
- **Storage**: 1GB free space
- **GPU**: Integrated graphics (CPU-only mode)

### Recommended Requirements
- **CPU**: AMD Ryzen 7 (5th Gen or newer)
- **RAM**: 16GB
- **Storage**: 2GB free space
- **GPU**: AMD Radeon RX 6000 series or newer (for GPU acceleration)

---

## 8. Software Requirements

### Operating Systems
- **Windows**: Windows 11 (64-bit)
- **Linux**: Ubuntu 22.04 LTS or newer

### Runtime Dependencies
- **Python**: 3.10 or higher
- **ONNX Runtime**: 1.15+ with AMD DirectML support (Windows) or ROCm support (Linux)
- **ROCm**: 5.4+ (for GPU acceleration on Linux)
- **DirectML**: Latest version (for GPU acceleration on Windows)

### Development Dependencies
- **Build Tools**: CMake 3.20+, GCC 11+ (Linux) or MSVC 2022 (Windows)
- **Package Manager**: pip 23+
- **Version Control**: Git 2.30+

---

## 9. Security & Privacy Requirements

### Data Protection
- All threat analysis performed locally
- No external network communication for core features
- Encrypted local storage for threat logs
- Secure deletion of temporary analysis files
- No persistent user identifiers

### Code Security
- Regular security audits of codebase
- Dependency vulnerability scanning
- Signed releases with checksum verification
- Sandboxed execution environment for script analysis
- Principle of least privilege for system access

### Compliance
- GDPR-compliant (no personal data collection)
- FERPA-friendly for educational environments
- Open-source license (MIT/Apache 2.0)
- No third-party tracking or analytics

---

## 10. Explainability Requirements

### AI Model Transparency
- Provide reasoning for each threat detection
- Display confidence scores for predictions
- Highlight specific code patterns triggering alerts
- Explain feature importance in decisions

### User-Facing Explanations
- Use plain language (8th-grade reading level)
- Avoid technical jargon unless necessary
- Provide analogies for complex concepts
- Include visual aids (icons, color coding)
- Offer "Learn More" links to educational resources

### Actionable Insights
- Suggest specific remediation steps
- Prioritize threats by severity
- Provide context for false positives
- Explain why certain behaviors are risky

---

## 11. Future Scope

### Phase 2 Enhancements
- Support for macOS (Apple Silicon)
- Browser extension for real-time web threat detection
- Integration with popular IDEs (VS Code, PyCharm)
- Community-driven threat signature updates
- Multi-language support (Spanish, Mandarin, Hindi)

### Phase 3 Features
- Federated learning for collaborative threat intelligence (privacy-preserving)
- Advanced phishing detection for emails
- USB device security scanning
- Network traffic analysis dashboard
- Gamified security education module

### Long-Term Vision
- Expand to NVIDIA and Intel hardware optimization
- Mobile app for Android (on-device AI)
- Integration with Learning Management Systems (LMS)
- Certification program for student cybersecurity awareness

---

## 12. Assumptions & Constraints

### Assumptions
- Users have basic computer literacy
- AMD hardware is available for optimal performance
- Students have administrative access to install software
- Internet connection available for initial setup and model downloads
- Users consent to local file system monitoring

### Constraints
- Limited to AMD hardware optimization (no NVIDIA CUDA support in v1.0)
- Requires Python runtime (not standalone executable)
- Windows 11 and Ubuntu 22.04+ only (no legacy OS support)
- AI models limited to <200MB for fast loading
- Real-time monitoring may impact battery life on laptops

### Known Limitations
- Cannot detect zero-day exploits without model updates
- Limited effectiveness against highly obfuscated malware
- Requires periodic model updates for new threat patterns
- May generate false positives on legitimate developer tools
- GPU acceleration unavailable on non-AMD hardware

---

## Success Metrics

- **Detection Accuracy**: >95% true positive rate
- **False Positive Rate**: <5%
- **Performance**: <100ms inference time
- **User Satisfaction**: >4.5/5 rating
- **Adoption**: 10,000+ active users in first year
- **Privacy**: Zero data breaches or privacy incidents

---

## Contributing

We welcome contributions from the community! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

EdgeGuardian is released under the MIT License. See [LICENSE](LICENSE) for details.

---

**Built with ❤️ for students, by students. Powered by AMD.**

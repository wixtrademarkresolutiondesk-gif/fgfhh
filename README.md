<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Clickjacking Vulnerability Assessment</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background: #f5f5f5;
      color: #333;
      line-height: 1.6;
      padding: 20px;
    }
    
    .container {
      max-width: 1200px;
      margin: 0 auto;
      background: white;
      border-radius: 8px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      overflow: hidden;
    }
    
    header {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      padding: 30px 40px;
    }
    
    header h1 {
      font-size: 28px;
      margin-bottom: 10px;
      font-weight: 600;
    }
    
    header p {
      font-size: 16px;
      opacity: 0.95;
    }
    
    .content {
      padding: 40px;
    }
    
    .warning-box {
      background: #fff3cd;
      border-left: 4px solid #ffc107;
      padding: 20px;
      margin-bottom: 30px;
      border-radius: 4px;
      display: none;
    }
    
    .warning-box.active {
      display: block;
    }
    
    .warning-box h2 {
      color: #856404;
      font-size: 20px;
      margin-bottom: 10px;
      font-weight: 600;
    }
    
    .warning-box p {
      color: #856404;
      margin-bottom: 8px;
    }
    
    .success-box {
      background: #d4edda;
      border-left: 4px solid #28a745;
      padding: 20px;
      margin-bottom: 30px;
      border-radius: 4px;
      display: none;
    }
    
    .success-box.active {
      display: block;
    }
    
    .success-box h2 {
      color: #155724;
      font-size: 20px;
      margin-bottom: 10px;
      font-weight: 600;
    }
    
    .success-box p {
      color: #155724;
      margin-bottom: 8px;
    }
    
    .demo-section {
      margin: 40px 0;
    }
    
    .demo-section h3 {
      font-size: 20px;
      margin-bottom: 15px;
      color: #333;
      font-weight: 600;
    }
    
    .url-tester {
      background: #f9f9f9;
      padding: 25px;
      border-radius: 8px;
      margin-bottom: 30px;
      border: 1px solid #e0e0e0;
    }
    
    .url-input-group {
      display: flex;
      gap: 10px;
      margin: 20px 0;
    }
    
    .url-input-group input {
      flex: 1;
      padding: 12px;
      border: 2px solid #ddd;
      border-radius: 4px;
      font-size: 14px;
      transition: border-color 0.3s;
    }
    
    .url-input-group input:focus {
      outline: none;
      border-color: #667eea;
    }
    
    .url-input-group button {
      padding: 12px 32px;
      background: #667eea;
      color: white;
      border: none;
      border-radius: 4px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.3s;
      font-size: 14px;
    }
    
    .url-input-group button:hover {
      background: #5568d3;
      transform: translateY(-1px);
      box-shadow: 0 4px 8px rgba(102, 126, 234, 0.3);
    }
    
    .iframe-container {
      position: relative;
      width: 100%;
      height: 600px;
      margin: 20px 0;
      border: 2px solid #e0e0e0;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      background: white;
    }
    
    .iframe-container.vulnerable {
      border-color: #ff3b30;
      box-shadow: 0 0 20px rgba(255, 59, 48, 0.2);
    }
    
    .iframe-container iframe {
      width: 100%;
      height: 100%;
      border: none;
    }
    
    .blocked-message {
      display: flex;
      width: 100%;
      height: 100%;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #f9f9f9;
      padding: 40px;
      text-align: center;
    }
    
    .blocked-message .icon {
      font-size: 64px;
      margin-bottom: 20px;
    }
    
    .blocked-message h4 {
      color: #28a745;
      font-size: 22px;
      margin-bottom: 15px;
    }
    
    .blocked-message p {
      color: #666;
      max-width: 500px;
      margin-bottom: 10px;
    }
    
    .overlay-demo {
      position: absolute;
      top: 120px;
      left: 100px;
      width: 350px;
      height: 180px;
      background: rgba(255, 59, 48, 0.25);
      border: 3px dashed #ff3b30;
      border-radius: 8px;
      z-index: 10;
      pointer-events: none;
      display: none;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(2px);
      animation: pulse 2s infinite;
    }
    
    .overlay-demo.active {
      display: flex;
    }
    
    @keyframes pulse {
      0%, 100% { 
        opacity: 0.25; 
        transform: scale(1);
      }
      50% { 
        opacity: 0.4;
        transform: scale(1.02);
      }
    }
    
    .overlay-label {
      background: #ff3b30;
      color: white;
      padding: 10px 20px;
      border-radius: 25px;
      font-weight: 600;
      font-size: 14px;
      box-shadow: 0 4px 12px rgba(255, 59, 48, 0.4);
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }
    
    .status-badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 20px;
      font-size: 13px;
      font-weight: 600;
      margin-left: 10px;
    }
    
    .status-badge.vulnerable {
      background: #ff3b30;
      color: white;
    }
    
    .status-badge.protected {
      background: #28a745;
      color: white;
    }
    
    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
      margin: 30px 0;
    }
    
    .info-card {
      background: #f9f9f9;
      padding: 25px;
      border-radius: 8px;
      border: 1px solid #e0e0e0;
      transition: all 0.3s;
    }
    
    .info-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    
    .info-card h4 {
      color: #667eea;
      font-size: 18px;
      margin-bottom: 12px;
      font-weight: 600;
    }
    
    .info-card ul {
      list-style: none;
      padding-left: 0;
    }
    
    .info-card li {
      padding: 8px 0;
      padding-left: 24px;
      position: relative;
    }
    
    .info-card li:before {
      content: "→";
      position: absolute;
      left: 0;
      color: #667eea;
      font-weight: bold;
    }
    
    .solution-box {
      background: #d4edda;
      border-left: 4px solid #28a745;
      padding: 25px;
      margin-top: 30px;
      border-radius: 4px;
    }
    
    .solution-box h3 {
      color: #155724;
      font-size: 20px;
      margin-bottom: 15px;
      font-weight: 600;
    }
    
    .code-block {
      background: #2d2d2d;
      color: #f8f8f2;
      padding: 20px;
      border-radius: 6px;
      font-family: 'Monaco', 'Courier New', monospace;
      font-size: 13px;
      overflow-x: auto;
      margin: 15px 0;
      border: 1px solid #1a1a1a;
      line-height: 1.6;
    }
    
    .code-block .comment {
      color: #6a9955;
    }
    
    footer {
      background: #f9f9f9;
      padding: 20px 40px;
      text-align: center;
      color: #666;
      font-size: 14px;
      border-top: 1px solid #e0e0e0;
    }
    
    .loading {
      display: none;
      text-align: center;
      padding: 40px;
      color: #666;
    }
    
    .loading.active {
      display: block;
    }
    
    .spinner {
      border: 3px solid #f3f3f3;
      border-top: 3px solid #667eea;
      border-radius: 50%;
      width: 40px;
      height: 40px;
      animation: spin 1s linear infinite;
      margin: 0 auto 15px;
    }
    
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>🔒 Clickjacking Vulnerability Assessment Tool</h1>
      <p>Test websites for iframe embedding vulnerabilities and clickjacking risks</p>
    </header>
    
    <div class="content">
      <div class="url-tester">
        <h3>Test a Website for Clickjacking Vulnerability</h3>
        <p style="color: #666; margin: 15px 0;">Enter any website URL to check if it can be embedded in an iframe, which may indicate a clickjacking vulnerability.</p>
        
        <div class="url-input-group">
          <input 
            type="text" 
            id="urlInput" 
            placeholder="https://example.com" 
            value="https://www.inspiringhands"
          >
          <button onclick="testURL()">🔍 Analyze Security</button>
        </div>
      </div>
      
      <div class="warning-box" id="warningBox">
        <h2>⚠️ Vulnerability Detected <span class="status-badge vulnerable">HIGH RISK</span></h2>
        <p><strong>Security Issue:</strong> This website can be embedded in iframes and is vulnerable to clickjacking attacks.</p>
        <p><strong>Impact:</strong> Attackers can overlay this site with malicious elements to intercept user clicks, steal credentials, or perform unauthorized actions.</p>
        <p><strong>Evidence:</strong> The website loaded successfully in an iframe, indicating missing or misconfigured frame protection headers.</p>
      </div>
      
      <div class="success-box" id="successBox">
        <h2>✅ Website is Protected <span class="status-badge protected">SECURE</span></h2>
        <p><strong>Security Status:</strong> This website has proper security headers configured to prevent iframe embedding.</p>
        <p><strong>Protection Active:</strong> X-Frame-Options or Content-Security-Policy frame-ancestors directive is properly implemented.</p>
        <p><strong>Result:</strong> The website cannot be exploited through clickjacking attacks.</p>
      </div>
      
      <div class="demo-section">
        <h3 id="demoTitle">Vulnerability Demonstration</h3>
        
        <div class="loading" id="loadingIndicator">
          <div class="spinner"></div>
          <p>Testing website security...</p>
        </div>
        
        <div class="iframe-container" id="iframeContainer">
          <iframe id="testFrame" sandbox="allow-same-origin allow-scripts allow-forms"></iframe>
          <div class="overlay-demo" id="overlayDemo">
            <span class="overlay-label">⚠️ Vulnerable Click Zone</span>
          </div>
          <div class="blocked-message" id="blockedMessage">
            <div class="icon">✅</div>
            <h4>Security Headers Active</h4>
            <p>This website cannot be embedded in an iframe due to properly configured security headers.</p>
            <p style="margin-top: 15px;"><strong>This is the correct security posture.</strong> The website is protected against clickjacking attacks.</p>
          </div>
        </div>
        
        <p id="explanationText" style="margin-top: 15px; padding: 15px; background: #f9f9f9; border-radius: 6px; color: #666; display: none;">
          <strong>How the attack works:</strong> The red highlighted area shows where an attacker could position transparent malicious elements. When users interact with what appears to be the legitimate website, they're actually clicking on invisible elements controlled by the attacker, potentially authorizing transactions, changing settings, or revealing sensitive information.
        </p>
      </div>
      
      <div class="info-grid">
        <div class="info-card">
          <h4>🎯 Attack Vectors</h4>
          <ul>
            <li>Transparent iframe overlay hijacking</li>
            <li>UI redress attacks</li>
            <li>Credential theft and session hijacking</li>
            <li>Unauthorized transaction authorization</li>
            <li>Social engineering via visual deception</li>
            <li>Cross-site request forgery amplification</li>
          </ul>
        </div>
        
        <div class="info-card">
          <h4>🛡️ Risk Assessment</h4>
          <ul>
            <li><strong>OWASP Category:</strong> A05:2021 Security Misconfiguration</li>
            <li><strong>CVSS Severity:</strong> Medium to High (6.5-8.5)</li>
            <li><strong>Exploitability:</strong> Low complexity</li>
            <li><strong>User Impact:</strong> Confidentiality & Integrity loss</li>
            <li><strong>Common Targets:</strong> Banking, e-commerce, admin panels</li>
          </ul>
        </div>
      </div>
      
      <div class="solution-box">
        <h3>✅ Security Implementation Guide</h3>
        
        <h4 style="margin-top: 20px; color: #155724;">1. X-Frame-Options Header (Legacy Support)</h4>
        <p style="color: #155724;">Implement frame protection for older browsers:</p>
        
        <div class="code-block">
<span class="comment"># Apache Configuration</span>
Header always set X-Frame-Options "DENY"
<span class="comment"># or for same-origin only:</span>
Header always set X-Frame-Options "SAMEORIGIN"

<span class="comment"># Nginx Configuration</span>
add_header X-Frame-Options "DENY" always;
<span class="comment"># or for same-origin only:</span>
add_header X-Frame-Options "SAMEORIGIN" always;
        </div>
        
        <h4 style="margin-top: 20px; color: #155724;">2. Content-Security-Policy (Modern Standard)</h4>
        <p style="color: #155724;">Implement CSP frame-ancestors directive for comprehensive protection:</p>
        
        <div class="code-block">
<span class="comment"># Block all framing</span>
Content-Security-Policy: frame-ancestors 'none'

<span class="comment"># Allow same-origin framing only</span>
Content-Security-Policy: frame-ancestors 'self'

<span class="comment"># Allow specific trusted domains</span>
Content-Security-Policy: frame-ancestors 'self' https://trusted-partner.com
        </div>
        
        <h4 style="margin-top: 20px; color: #155724;">3. Server-Side Implementation Examples</h4>
        
        <div class="code-block">
<span class="comment">// Express.js (Node.js)</span>
const helmet = require('helmet');
app.use(helmet.frameguard({ action: 'deny' }));

<span class="comment">// Django (Python)</span>
X_FRAME_OPTIONS = 'DENY'
SECURE_CONTENT_TYPE_NOSNIFF = True

<span class="comment">// ASP.NET Core (C#)</span>
app.Use(async (context, next) => {
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    await next();
});
        </div>
        
        <h4 style="margin-top: 20px; color: #155724;">4. Verification Steps</h4>
        <ul style="margin-left: 24px; margin-top: 10px; color: #155724;">
          <li>Test with browser developer tools (Network tab → Response Headers)</li>
          <li>Use <strong>securityheaders.com</strong> for automated scanning</li>
          <li>Check <strong>Mozilla Observatory</strong> for comprehensive security audit</li>
          <li>Verify with <strong>OWASP ZAP</strong> penetration testing tool</li>
          <li>Monitor with <strong>Content-Security-Policy-Report-Only</strong> before full deployment</li>
        </ul>
      </div>
    </div>
    
    <footer>
      <p><strong>Educational Tool:</strong> This demonstration is for security awareness and testing purposes only. Always obtain proper authorization before testing websites you don't own.</p>
      <p style="margin-top: 10px;">Report vulnerabilities responsibly through appropriate disclosure channels.</p>
    </footer>
  </div>
  
  <script>
    function testURL() {
      const url = document.getElementById('urlInput').value.trim();
      
      if (!url) {
        alert('Please enter a valid URL');
        return;
      }
      
      // Add protocol if missing
      let testUrl = url;
      if (!testUrl.startsWith('http://') && !testUrl.startsWith('https://')) {
        testUrl = 'https://' + testUrl;
      }
      
      const iframe = document.getElementById('testFrame');
      const iframeContainer = document.getElementById('iframeContainer');
      const blockedMessage = document.getElementById('blockedMessage');
      const overlayDemo = document.getElementById('overlayDemo');
      const warningBox = document.getElementById('warningBox');
      const successBox = document.getElementById('successBox');
      const loadingIndicator = document.getElementById('loadingIndicator');
      const explanationText = document.getElementById('explanationText');
      const demoTitle = document.getElementById('demoTitle');
      
      // Reset state
      warningBox.classList.remove('active');
      successBox.classList.remove('active');
      blockedMessage.style.display = 'none';
      overlayDemo.classList.remove('active');
      iframeContainer.classList.remove('vulnerable');
      iframe.style.display = 'none';
      loadingIndicator.classList.add('active');
      explanationText.style.display = 'none';
      
      // Try to load the URL
      iframe.src = testUrl;
      
      let loadTimeout;
      let hasLoaded = false;
      
      // Listen for successful load
      iframe.onload = function() {
        clearTimeout(loadTimeout);
        hasLoaded = true;
        
        setTimeout(() => {
          loadingIndicator.classList.remove('active');
          
          try {
            // Try to access iframe content
            const iframeDoc = iframe.contentDocument || iframe.contentWindow.document;
            
            if (iframeDoc && iframeDoc.location.href !== 'about:blank') {
              // Successfully loaded - vulnerable!
              iframe.style.display = 'block';
              overlayDemo.classList.add('active');
              warningBox.classList.add('active');
              iframeContainer.classList.add('vulnerable');
              explanationText.style.display = 'block';
              demoTitle.textContent = 'Live Vulnerability Demonstration - Website is Exposed';
              demoTitle.style.color = '#ff3b30';
            }
          } catch (e) {
            // Cross-origin, but still loaded - still vulnerable!
            iframe.style.display = 'block';
            overlayDemo.classList.add('active');
            warningBox.classList.add('active');
            iframeContainer.classList.add('vulnerable');
            explanationText.style.display = 'block';
            demoTitle.textContent = 'Live Vulnerability Demonstration - Website is Exposed';
            demoTitle.style.color = '#ff3b30';
          }
        }, 500);
      };
      
      // Listen for load errors
      iframe.onerror = function() {
        clearTimeout(loadTimeout);
        loadingIndicator.classList.remove('active');
        blockedMessage.style.display = 'flex';
        successBox.classList.add('active');
        demoTitle.textContent = 'Security Test Result';
        demoTitle.style.color = '#28a745';
      };
      
      // Timeout fallback - if nothing happens after 5 seconds, assume blocked
      loadTimeout = setTimeout(() => {
        if (!hasLoaded) {
          loadingIndicator.classList.remove('active');
          blockedMessage.style.display = 'flex';
          successBox.classList.add('active');
          demoTitle.textContent = 'Security Test Result';
          demoTitle.style.color = '#28a745';
        }
      }, 5000);
    }
    
    // Test initial URL on load
    window.addEventListener('load', () => {
      testURL();
    });
  </script>
</body>
</html>

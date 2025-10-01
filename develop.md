


D:\n8n>npm init -y
Wrote to D:\n8n\package.json:

{
  "name": "n8n",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs",
  "description": ""
}

D:\n8n>npm install n8n

semver  <5.7.2
Severity: high
semver vulnerable to Regular Expression Denial of Service - https://github.com/advisories/GHSA-c2qf-rxjj-qqgw
fix available via `npm audit fix`
node_modules/utf7/node_modules/semver
  utf7  >=1.0.2
  Depends on vulnerable versions of semver
  node_modules/utf7
    imap  >=0.8.18
    Depends on vulnerable versions of utf7
    node_modules/imap
      @n8n/imap  <=0.8.0 || >=0.9.0
      Depends on vulnerable versions of imap
      node_modules/@n8n/imap

25 vulnerabilities (4 moderate, 6 high, 15 critical)

安全漏洞 (Vulnerabilities)
訊息	意義
28 vulnerabilities (6 moderate, 7 high, 15 critical)	npm 審計發現了 28 個安全漏洞，其中 15 個被標記為「嚴重 (critical)」。
To address all issues, run: npm audit fix	建議執行此指令，它會嘗試自動更新受影響的套件至修復漏洞的版本。
Run npm audit for details.	執行此指令可以查看每個漏洞的詳細資訊、受影響的套件以及解決方案。





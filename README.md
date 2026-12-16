# Firewall Rules Practice

A browser-based cybersecurity lab for practicing firewall rule configuration.

## Run the lab

The lab uses Python's built-in web server; no package installation is required.

### In VS Code

1. Open this repository as your workspace.
2. Do the command Ctrl+Shift+P
2. Select **Tasks: Run Task**.
3. Select **Run Firewall Lab**.
4. Open [http://localhost:8000](http://localhost:8000) in your browser. The root page redirects to the lab.

### From a terminal

From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Leave the terminal running while you use the lab. Press **Ctrl+C** in that terminal to stop the server. If using a remote Codespace, open or forward port **8000** in the Ports panel and use the provided forwarded URL.

## Lab basics

- Each scenario presents two traffic requests. Some require allowing traffic; others require denying it, including Telnet, FTP, SSH, or DNS examples.
- Choose a firewall (A–D) from the configuration panel or click its node on the network map.
- Build a rule by selecting its source IP, destination IP, protocol, port, and action, then click **Add Rule**.
- Match the scenario's requested action (**Allow** or **Deny**) and add the rule to both the source subnet's and destination subnet's firewalls.
- The protocol field is part of the rule match: for example, the lab distinguishes TCP web/SSH traffic from UDP DNS traffic. Choosing the right port with the wrong protocol will not satisfy the scenario.
- Click a firewall node to review its active rules. Use **Edit** to load a rule into the form and update it, **Delete** to remove it, or **Copy** to copy it for reuse.
- To paste a copied rule, select the destination firewall and click **Paste copied rule** in the configuration panel. You can paste the same copied rule more than once.
- Click **Submit Answer** to check your configuration. An incomplete result lets you return to the current lab or start a different scenario. A correct result offers the next scenario.

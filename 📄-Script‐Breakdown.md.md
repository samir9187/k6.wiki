### 📄 **Execution-Guide.md**

```md
# 🚀 How to Run the Test

Use the following command inside your EC2 instance:

```bash
k6 run --summary-trend-stats="min,max,med,p(90),p(95),p(99)" script_name.js
📤 Export Results to JSON

k6 run --summary-export=summary.json script_name.js
The JSON file can be imported into analysis/reporting tools.
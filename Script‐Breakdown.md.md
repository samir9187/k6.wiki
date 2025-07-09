# 🧩 Script Breakdown

## 1. Module Imports
```js
import http from 'k6/http';
import { sleep } from 'k6';
import { Counter } from 'k6/metrics';
2. Define Counters

const counter_200 = new Counter('counter_200');
const counter_400 = new Counter('counter_400');
// ... Add more for 401, 403, 404, 500, etc.
3. Payload Variants

const payloads = [
  { data: "encrypted_payload_1==" },
  { data: "encrypted_payload_2==" },
  // Add more as needed
];
4. Stages Configuration

const stages = Array.from({ length: 500 }, (_, i) => ({
  target: i + 1,
  duration: '1s',
}));
stages.push({ target: 0, duration: '10s' });
5. Execution Options

export const options = {
  scenarios: {
    ramp_up_test: {
      executor: 'ramping-arrival-rate',
      startRate: 5,
      timeUnit: '1s',
      preAllocatedVUs: 75,
      maxVUs: 200,
      stages: stages,
    },
  },
};
📝 Option Descriptions
Option	Description
scenarios	Defines the execution strategy
ramp_up_test	A named scenario
executor	Controls the traffic pattern (ramping arrival rate)
startRate	Initial number of iterations per second
timeUnit	Base unit for startRate and stage rates
preAllocatedVUs	Pre-created virtual users to avoid startup latency
maxVUs	Max virtual users K6 can scale to
stages	Array of steps for increasing/decreasing traffic

6. Main Function

export default function () {
  const url = 'https://cloudapiuat.kfintech.com/rule/clear-units';
  const randomPayload = payloads[Math.floor(Math.random() * payloads.length)];
  const payload = JSON.stringify(randomPayload);

  const params = {
    headers: {
      'Content-Type': 'application/json',
      'key': 'YOUR_API_KEY_HERE',
      'Authorization': 'Bearer YOUR_LONG_JWT_TOKEN_HERE',
    },
  };

  const res = http.post(url, payload, params);

  if (res.status !== 200) {
    console.error(`Error: ${res.status} - ${res.body}`);
  }

  switch (res.status) {
    case 200: counter_200.add(1); break;
    case 400: counter_400.add(1); break;
    case 401: counter_401.add(1); break;
    case 403: counter_403.add(1); break;
    case 404: counter_404.add(1); break;
    case 408: counter_408.add(1); break;
    case 429: counter_429.add(1); break;
    case 500: counter_500.add(1); break;
    case 502: counter_502.add(1); break;
    case 503: counter_503.add(1); break;
    case 504: counter_504.add(1); break;
    default:  counter_other.add(1); break;
  }

  sleep(1);
}

Below is how code snippets and external links are defined in raw text.

Code: <pre><code> "code snippet" </code></pre>
Example:
        **<pre><code>**for (const [reportKey, reportValue] of Object.entries(value)) {
        //  console.log(reportKey, reportValue);
        // this[&quot;reportKey&quot;] = reportKey;
        if (
          reportKey.toUpperCase() != horizontal &amp;&amp;
          reportKey.toUpperCase() != vertical
        ) {
          // this[&quot;reportKey&quot;] = this.getMetricsName(this[&quot;reportKey&quot;]);
          let rK = this.getMetricsName(reportKey);
          // let dataSet = [];

          // dataSet.push(
          let dataset = {
            x: xAxis,
            y: yAxis,
            value: reportValue,
            &quot;x-axis&quot;: horizontal,
            &quot;y-axis&quot;: vertical,
            &quot;x-name&quot;: value.PROCESSING_DAY,
            &quot;y-name&quot;: value.PROCESSING_TIME
          };
          // );
          if (!(rK[0] in reportKeyData)) {
            reportKeyData[rK[0]] = [];
          }
          reportKeyData[rK[0]].push(dataset);
          // reportKeyData[this[&quot;reportKey&quot;][0]] = dataSet;
        }
      }
**</code></pre>**

External Links: <p>LINK : "link" </a></p>
Example: **<p>LINK **: <a href="https://stackblitz.com/edit/angular-data-service-sample-64gcpa" rel="nofollow noreferrer">https://stackblitz.com/edit/angular-data-service-sample-64gcpa**</a></p>**
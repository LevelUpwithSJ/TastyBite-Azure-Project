# Episode 9 – Monitor TastyBite Using Application Insights 

## Objective

Monitor the TastyBite application using Azure Application Insights and understand application requests, failures, and response times.

## 1. Enable Application Insights

1. Open the Azure Portal.
2. Navigate to the App Service `samplewebapp1`.
3. Under the left menu, find **Monitoring → Application Insights**.
4. Select **Enable** or **Turn on**.
5. If asked to create a new resource, use the following details:

| Setting | Value |
|---|---|
| Resource Name | appi-tastybite |
| Resource Group | RG-TastyBite |
| Region | Central India |

6. Complete the configuration.
7. Save the changes.

## 2. Generate Application Activity

1. Open the TastyBite application using its public Azure website URL.
2. Refresh the website a few times.
3. Open the menu page.
4. Place a test order.
5. Open the orders page.

These activities generate application requests that we can monitor through Application Insights.

## 3. Open Application Insights Logs

1. Open the `appi-tastybite` Application Insights resource.
2. Under **Monitoring**, select **Logs**.
3. Open a new query window.
4. Execute the following query to view request statistics:

``` id="w7h3kp"
requests
| summarize TotalRequests=count(),
            Successful=countif(success == true),
            Failed=countif(success == false)
```

5. Select **Run**.
6. Review the total, successful, and failed request counts.

## 4. Analyze Request Duration

To understand application response times, execute:

``` id="n5q8vz"
requests
| summarize AverageDuration=avg(duration),
            MaximumDuration=max(duration)
    by name
| order by AverageDuration desc
```

1. Select **Run**.
2. Review the average and maximum duration for each request.
3. Identify which application requests take more time to complete.

## 5. Generate More Activity and Review Results

1. Return to the TastyBite website.
2. Refresh the website and navigate through different pages.
3. Place another test order.
4. Return to Application Insights Logs.
5. Run the queries again.
6. Compare the results with the previous execution.

## Outcome

Successfully enabled Application Insights for TastyBite, generated application activity, and used KQL queries to understand request statistics and response times.


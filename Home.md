Welcome to the metrics-playground wiki!

# Neat Chronograph Queries
SELECT "oneMinuteRate" FROM metrics.."convert_timer" WHERE tmpltime() group by thing
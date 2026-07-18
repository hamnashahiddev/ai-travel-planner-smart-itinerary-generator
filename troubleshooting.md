# 🛠️ Troubleshooting Guide

# AI Travel Planner & Smart Itinerary Generator

This guide covers the most common issues you may encounter while setting up or running the project, along with recommended solutions.

---

# 📋 Table of Contents

- Workflow Issues
- Google Forms
- Google Sheets
- AI Agent
- Weather Service
- Gmail
- API Issues
- n8n Errors
- Performance Issues
- Frequently Asked Problems
- Getting Help

---

# 🚀 Workflow Issues

## Workflow does not start

### Possible Causes

- Workflow is inactive.
- Trigger is not configured correctly.
- Google Form is not connected.
- Required credentials are missing.

### Solution

- Ensure the workflow is activated.
- Verify the Google Forms trigger configuration.
- Confirm all required credentials are connected.
- Test the trigger manually.

---

## Workflow stops unexpectedly

### Possible Causes

- Validation failed.
- Missing required fields.
- API request failed.
- AI Agent encountered an error.

### Solution

- Check the execution log in n8n.
- Verify that all required form fields are completed.
- Review any failed nodes for error details.
- Retry the execution after fixing the issue.

---

# 📝 Google Forms

## Form submission does not trigger the workflow

### Solution

- Verify the trigger node is active.
- Ensure the correct Google account is connected.
- Submit a new form response after activating the workflow.
- Refresh the trigger if necessary.

---

## Missing form data

### Solution

- Confirm field names match those used in the workflow.
- Check that required fields are not empty.
- Reconnect the Google Forms integration if field mappings have changed.

---

# 📊 Google Sheets

## Data is not written to Google Sheets

### Possible Causes

- Invalid Spreadsheet ID.
- Insufficient permissions.
- Authentication issue.

### Solution

- Verify the Spreadsheet ID.
- Ensure the connected Google account has edit access.
- Reauthenticate the Google Sheets credential.

---

## Duplicate records

### Solution

- Check whether the workflow was executed multiple times.
- Add validation or deduplication logic if required.

---

# 🤖 AI Agent

## AI Agent reaches the maximum number of iterations

### Error

```
Max iterations reached.
```

### Cause

The AI Agent repeatedly calls tools without reaching a final response.

### Solution

- Improve the system prompt.
- Ensure tool descriptions are clear.
- Limit unnecessary tool usage.
- Verify each tool returns the expected data.

---

## AI returns empty output

### Possible Causes

- Missing traveler information.
- Invalid AI prompt.
- Incorrect output mapping.

### Solution

- Verify all required inputs are present.
- Check the AI prompt.
- Review the Structured Output configuration.
- Confirm field mappings in downstream nodes.

---

## AI recommendations are inaccurate

### Solution

- Provide more detailed traveler preferences.
- Increase prompt specificity.
- Include weather information before itinerary generation.

---

# 🌤️ Weather Service

## Weather data is missing

### Possible Causes

- Invalid destination.
- Geocoding failed.
- Weather API unavailable.

### Solution

- Verify the destination name.
- Check the Geocoding API response.
- Confirm latitude and longitude are returned before requesting the forecast.

---

## Country is missing

### Solution

- Ensure the Geocoding API returned a valid result.
- Verify the response mapping in the Edit Fields node.

---

## Temperatures are incorrect

### Solution

- Confirm the latitude and longitude are correct.
- Check the field mappings for:
  - `temperature_2m_max`
  - `temperature_2m_min`

---

## Open-Meteo API returns no results

### Solution

- Test the API endpoint manually.
- Verify query parameters.
- Ensure the destination is spelled correctly.

---

# 🗺️ OpenStreetMap (Overpass API)

## Overpass API timeout

### Error

```
Dispatcher timeout
The server is probably too busy.
```

### Cause

The public Overpass server is temporarily overloaded.

### Solution

- Wait a few minutes and try again.
- Reduce the complexity of the query.
- Use an alternative Overpass API instance if needed.

---

## No attractions found

### Possible Causes

- Small destination.
- Limited OpenStreetMap data.
- Search radius is too small.

### Solution

- Increase the search radius.
- Verify the destination coordinates.
- Allow the AI Agent to generate fallback recommendations.

---

# 📧 Gmail

## Email is not sent

### Possible Causes

- Invalid credentials.
- OAuth token expired.
- Recipient address is incorrect.

### Solution

- Reauthenticate Gmail.
- Verify recipient email.
- Check the Gmail node for errors.

---

## Email formatting is incorrect

### Solution

- Review the email body template.
- Verify field mappings.
- Ensure HTML formatting is valid if HTML emails are used.

---

# 🌐 API Issues

## HTTP Request node fails

### Solution

- Verify the endpoint URL.
- Check query parameters.
- Confirm internet connectivity.
- Review the HTTP status code.

---

## 400 Bad Request

### Cause

Invalid request parameters.

### Solution

- Verify all required query parameters.
- Check field mappings.
- Ensure expressions resolve correctly.

---

## 401 Unauthorized

### Cause

Authentication failed.

### Solution

- Verify API credentials.
- Regenerate API keys if necessary.
- Reconnect the credential in n8n.

---

## 429 Too Many Requests

### Cause

API rate limit exceeded.

### Solution

- Wait before retrying.
- Reduce the number of requests.
- Add retry logic with delays.

---

# ⚙️ n8n Issues

## Invalid Expression

### Example

```
Invalid expression
```

### Solution

- Verify expression syntax.
- Ensure referenced nodes exist.
- Confirm the execution path reaches the referenced node.

---

## No path back to referenced node

### Cause

A node references data from another node that is not connected in the execution path.

### Solution

- Connect the required nodes.
- Pass data through intermediary nodes if needed.
- Use workflow inputs when calling sub-workflows.

---

## Node execution failed

### Solution

- Open the execution log.
- Inspect node input and output.
- Correct the failing configuration.
- Re-run the workflow.

---

# ⚡ Performance Issues

## Workflow is slow

### Possible Causes

- Multiple external API calls.
- Slow AI response.
- High network latency.

### Solution

- Optimize workflow design.
- Remove unnecessary nodes.
- Minimize duplicate API requests.

---

## AI response takes too long

### Solution

- Simplify the AI prompt.
- Reduce unnecessary context.
- Avoid repeated tool calls.

---

# 🔒 Security

## API keys exposed

### Solution

- Immediately revoke the compromised key.
- Generate a new key.
- Store credentials securely.
- Never commit secrets to GitHub.

---

## Accidentally committed credentials

### Solution

- Remove the file from Git history.
- Rotate all exposed credentials.
- Update the repository with cleaned history if necessary.

---

# 📌 Best Practices

To keep the workflow stable:

- Keep workflows modular.
- Validate all user input.
- Use descriptive node names.
- Test each node independently.
- Avoid exposing credentials.
- Log important workflow events.
- Handle API failures gracefully.
- Keep documentation up to date.

---

# 🆘 Still Need Help?

If the issue persists:

1. Review the n8n execution log.
2. Check the node that failed.
3. Verify credentials and API endpoints.
4. Compare your workflow with the screenshots in the repository.
5. Open a GitHub Issue with:
   - A description of the problem
   - Steps to reproduce
   - Error message
   - Screenshots (if available)
   - n8n version
   - Relevant logs (excluding sensitive information)

---

# 📚 Related Documentation

For additional guidance, see:

- `README.md`
- `installation.md`
- `architecture.md`
- `node-explanation.md`
- `FAQ.md`
- `CONTRIBUTING.md`
- `CHANGELOG.md`

---

# 🎉 Final Note

Most issues can be resolved by carefully reviewing node configurations, API responses, and execution logs. Start by identifying the first node that fails, verify its inputs and outputs, and work through the workflow step by step.

If you discover a new issue or identify a better solution, contributions are always welcome. Helping improve the documentation benefits everyone who uses this project.
### Execution

Execute either of the following commands:

```bash
EYES_RUNNER=ufg npx playwright test
```
```bash
EYES_RUNNER=classic npx playwright test
```

#### Output

Since the five baseline-defining parameters are identical for both Classic and UFG executions, the same baseline is reused.

Step 1: Execute with UFG
```bash 
EYES_RUNNER=ufg npx playwright test
```
This is the first execution and creates the baseline
![alt text](screenshot/result1.png)


Step 2: Execute with Classic
```bash
EYES_RUNNER=classic npx playwright test
```
This is the second execution. It runs as a checkpoint against the existing baseline
![alt text](screenshot/result2.png)

### Using a Combination of UFG and Classic Runners
This project intentionally demonstrates a mixed-runner approach, where baselines are captured using UFG and checkpoints are validated using the Classic runner.


### Why Use Both UFG and Classic?

There are situations where:
- The application’s resources (for example, CSS or fonts) are initially accessible to UFG
- A later change—such as:
  - Package upgrades
  - Security hardening
  - Firewall or CDN restrictions  
  prevents UFG from accessing certain resources

When this happens:

- UFG may render incomplete or incorrect visuals
- Classic, which captures screenshots from a real browser session, may still render the page correctly

Instead of blocking visual testing entirely, teams can continue validation using the Classic runner.


## How This Combination Works

### Baseline Captured Using UFG

- UFG renders the page using DOM snapshots
- This baseline represents the intended visual state

### Checkpoint Captured Using Classic

- Classic captures a screenshot of the fully rendered page
- The checkpoint is compared against the existing UFG baseline

As long as the baseline-defining parameters match, **Applitools allows cross-runner comparison**.

---

## Baseline Compatibility Requirement

For Classic checkpoints to be compared against UFG baselines, the following parameters must be identical:

- `appName`
- `testName`
- Viewport size
- Browser
- Operating System (OS)

In this project, these parameters are intentionally aligned to enable baseline reuse across runners.


---

### Additional Information
In some situations, font rendering differences may be observed when comparing a local browser screenshot captured by the Classic runner with a UFG re-render, due to differences in rendering engines and operating environments.

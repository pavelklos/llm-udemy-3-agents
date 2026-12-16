# Resolving `OutputGuardrailTripwireTriggered` in OpenAI Agents SDK

## Why This Error Occurs

`OutputGuardrailTripwireTriggered: Guardrail OutputGuardrail triggered tripwire` is **intended behavior**, not a bug in your Jupyter environment or code setup.

In your notebook:
1. **`sales_agent_cowboy`** is explicitly instructed to `"Speak like a cowboy"`, producing an informal email (and often placeholders like `[Prospect Name]`).
2. **`email_guardrail`** runs the `checker` agent on the generated email and evaluates `is_professional` and `contains_placeholders`.
3. Because the email is unprofessional or contains placeholders, `tripwire_triggered` evaluates to `True`, causing the OpenAI Agents SDK to raise `OutputGuardrailTripwireTriggered` to block the invalid output from reaching the user.

---

## How to Resolve or Handle It

Depending on your goal, choose one of the three approaches below.

### 1. Catch the Exception Gracefully (Recommended for Production)

Wrap `Runner.run()` in a `try...except` block to intercept the blocked output, inspect the guardrail feedback (`output_info`), and prevent your notebook or application from crashing.

```python
from agents.exceptions import OutputGuardrailTripwireTriggered

try:
    result = await Runner.run(sales_agent_cowboy, "Write a cold sales email")
    print(result.final_output)
except OutputGuardrailTripwireTriggered as e:
    print("Guardrail blocked the email!")
    # Access the EmailReview object passed into output_info
    print("Review details:", e.guardrail_result.output.output_info)
```

### 2. Automatic Retry Loop Using Guardrail Feedback

If you want the agent to automatically fix its mistake when the guardrail trips, catch the exception and feed the review feedback back into a follow-up run.

```python
from agents.exceptions import OutputGuardrailTripwireTriggered

prompt = "Write a cold sales email"
max_retries = 3

for attempt in range(1, max_retries + 1):
    try:
        result = await Runner.run(sales_agent_cowboy, prompt)
        print("Success! Final Email:\n")
        print(result.final_output)
        break
    except OutputGuardrailTripwireTriggered as e:
        review = e.guardrail_result.output.output_info["review"]
        print(f"Attempt {attempt} blocked -> Professional: {review.is_professional}, Placeholders: {review.contains_placeholders}")
        prompt = (
            "Write a cold sales email for ComplAI. "
            "Your previous draft was rejected. Ensure the tone is strictly formal and professional, "
            "and do NOT include any bracketed placeholders like [Name] or [Company]."
        )
else:
    print("Failed to generate a compliant email after maximum retries.")
```

### 3. Fix the Agent's Instructions So It Passes on the First Try

If your goal is simply to see `Runner.run()` succeed without triggering the tripwire, remove the cowboy persona and explicitly forbid placeholders in the system instructions.

```python
clean_instructions = """
You are a sales agent working for ComplAI, 
a company that provides a SaaS tool for ensuring SOC2 compliance and preparing for audits, powered by AI.
Write a formal, professional cold sales email that is likely to get a response.
Do not use any placeholders such as [Name], [First Name], or [Company].
"""

clean_agent = Agent(
    name="Professional Sales Agent",
    instructions=clean_instructions,
    model=gemini_model,
    output_guardrails=[email_guardrail]
)

result = await Runner.run(clean_agent, "Write a cold sales email")
print(result.final_output)
```

### 4. Use Explicit Validation Instead of Framework Guardrails

As noted in the final section of your notebook, you can omit `output_guardrails` on the agent and validate the response manually using standard Python control flow.

```python
simple_cowboy = Agent(
    name="Simple Cowboy",
    instructions=cowboy_instructions,
    model=gemini_model
)

result = await Runner.run(simple_cowboy, "Write a cold sales email")
email = result.final_output

check_result = await Runner.run(checker, email)
review = check_result.final_output

if not review.is_professional or review.contains_placeholders:
    print("Blocked: The email is not professional or contains placeholders.")
    print(f"Review summary: {review}")
else:
    print("Approved! Sending email:\n")
    print(email)
```

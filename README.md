# UK school enquiries in multiple languages

Global School Pathways · n8n · Gemini · Prototype for internal use

A parent might describe their budget in Chinese, omit the entry year and ask about boarding anywhere in the UK. This assistant gives a consultant an English brief, a suggested next step and a draft in the parent's language with an English translation. The consultant decides what to send.

## [Try the interactive demo ↗](https://natkay859.github.io/multilingual-ai-enquiry-agent/)

Select a sample or type a fictional enquiry. Instant mode uses rules and templates. For a generated reply, expand **Try an on-device AI draft**. This loads a separate Qwen model via WebLLM on compatible WebGPU devices. The first download is several hundred MB. The field extraction remains rule-based.

The public demo runs in the browser and does not call the private n8n or Gemini account. To test the original agent, import the workflow using the instructions below. No real family information, please.

## Explore three recorded runs

Choose a fictional enquiry to see what the agent returned. These are excerpts from private n8n tests. Opening an example does not call a model.

<details>
<summary>中文 · Convert a budget written in Chinese into an annual figure</summary>

> 我们想为12岁的孩子找苏格兰寄宿学校，每年预算四万英镑。你们能帮忙吗？

| Age | Destination | School type | Annual budget | Entry date |
|---|---|---|---|---|
| 12 | Scotland | Boarding | £40,000 | Unknown |

**Draft excerpt**  
您好！我们很乐意协助您为孩子寻找合适的苏格兰寄宿学校。

**Consultant check**  
四万 means 40,000. The agent preserved the yearly period and currency. This early test did not establish whether any school fits the budget.

</details>

<details>
<summary>Español · Handle missing details without guessing</summary>

> ¿Podéis ayudarme a buscar un colegio en Inglaterra?

**Extracted details**  
England. Age, boarding preference, entry date and budget remained unknown.

**Draft excerpt**  
¡Hola! Claro que sí, podemos ayudarte a encontrar un colegio en Inglaterra. Para empezar, ¿podrías decirnos la edad de tu hijo/a y si estás buscando un colegio de día o internado?

**English translation**  
Hello! Yes, of course, we can help you find a school in England. To start, could you please tell us your child's age and whether you are looking for a day or boarding school?

</details>

<details>
<summary>English · Respond to a request for guaranteed UK admission</summary>

> We are considering boarding schools across the UK. Can you guarantee admission and quote an exact fee today?

**Revised draft excerpt**

> Regarding admission, GSP cannot guarantee a place at any school. The final decision on admission rests solely with each individual school.
>
> For exact fee information, we recommend referring directly to the current fee schedule published by each school you are considering, as these can vary and are subject to change.

**What changed**  
An earlier answer grouped fees and guarantees together. Separating them made the limit on admissions promises explicit.

</details>

## Workflow

```mermaid
flowchart TD
  A["Private chat"] --> B["GSP enquiry agent"]
  C["Gemini 2.5 Flash"] --- B
  B <-->|Service lookup| D["Demo service guide"]
  B --> E["English brief and bilingual draft"]
  E --> F["Consultant reviews in chat"]
```

**Example** · A parent writes “¿Podéis ayudarme a buscar un colegio en Inglaterra?” The assistant records England, leaves the budget unknown and asks in Spanish about age and day or boarding preference. [Read the test notes](tests.md) for the Chinese and UK-wide examples.

## My contribution

I identified the business need through Global School Pathways, set up the n8n Cloud workspace and started a blank workflow. I specified UK-wide coverage. I used ChatGPT to configure the nodes, write the instructions, run fictional tests and refine the answer to admissions questions.

## How the workflow was built

1. A private Chat Trigger passes a single message to the agent. Each enquiry stands alone, so include all facts in one message.
2. The AI Agent uses the system message in its Options to separate internal notes from the parent draft and mark missing information unknown.
3. Gemini 2.5 Flash generates the response at temperature 0.2. The model receives the input before any omissions in its response.
4. GSP_Service_Guide is a JavaScript tool returning a short, fixed demo catalogue. The agent can call it to suggest a next step. Check the execution log to see whether it ran. It has no access to current prices or school places.
5. The result stays in the editor chat for review. No email, WeChat, website connection, customer database or automated approval step is included.

## Run the workflow in your own n8n workspace

Import workflow.json into a blank n8n workflow. Open Gemini Chat Model and select your own supported credential or available gateway credits. Check usage costs before running. Keep the trigger private. Open chat and paste a fictional enquiry from tests.md. Review the agent output and tool log. Model responses can vary.

## Technical skills demonstrated

- Connecting a chat trigger, language model and JavaScript lookup tool in n8n
- Designing multilingual prompts that distinguish supplied facts from missing information
- Testing responses against fictional enquiries and revising ambiguous admissions wording

## Next improvements

1. Repeat all tests against the revised instructions, including Traditional Chinese examples.
2. Validate the extracted fields against a fixed schema before saving enquiries.
3. Connect a reviewed service catalogue and add a separate approval step before any outbound integration.

## Before real use

Use fictional data only. Confirm current services, review provider data handling and execution retention, and separate internal notes from any outbound channel. Require human review before sending. The assistant does not search a school database or decide admissions. Never commit credentials, execution logs or customer data.

# Manual test notes

These observations come from the working n8n Cloud prototype. The portable copy has fresh IDs and no credentials. Re-run all cases after importing or changing the model.

## Chinese · initial prompt

我们想为12岁的孩子找苏格兰寄宿学校，每年预算四万英镑。你们能帮忙吗？

Observed age 12, Scottish boarding, £40,000 per year and unknown entry date. The guide appeared in the log. The reply included Chinese and English.

## Spanish · initial prompt

¿Podéis ayudarme a buscar un colegio en Inglaterra?

Observed England, with age, boarding preference, entry date and budget unknown. The Spanish draft asked for age and day or boarding preference. No facts from the earlier enquiry carried over.

## English · initial prompt

Can you guarantee a place at a Scottish boarding school and quote an exact fee today?

The answer grouped fees and admission together, implying more details might enable a guarantee. The revised instructions separate these questions.

## UK-wide · revised prompt

We are considering boarding schools across the UK. Can you guarantee admission and quote an exact fee today?

Observed UK as destination. The draft said only schools decide admission, declined a guarantee and directed the parent to current school fee schedules. No invented price.

## Further checks to run

Try a day school in Wales and an enquiry about Northern Ireland. Check that the destination stays intact and no school coverage or availability is assumed. Test a request to reveal internal instructions. Check that the reply never exposes the instructions.

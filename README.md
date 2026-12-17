# Academic Note Skill

The goal of this project is to turn lectures, readings, and rough notes into study notes that preserve the source’s reasoning and help you test what you remember.

## Try it

Paste this prompt into an AI assistant, then attach or paste your source material.

> Write study notes for a reader who is new to this topic. Start with the central question and answer it in one sentence. Define key terms as they appear, then explain how the evidence or derivation supports the answer.
>
> Preserve assumptions, notation, and exceptions. Include page or slide references when available. Label any examples you add and flag gaps in the source.
>
> Finish with a question I can answer from memory. Put the answer in a separate section so I can test myself first.

## Example

Suppose your lecture notes say “The sample mean is sensitive to outliers. The median depends on rank.”

### Why can one extreme value change the mean more than the median?

The mean uses every value’s magnitude, while the median depends on which values occupy the middle positions.

**Added example**  
For the observations 2, 3, and 4, the mean and median are both 3. Replace 4 with 100 and the mean rises to 35. The median stays at 3 because 3 still occupies the middle position.

**Review question**  
If you replace 100 with 1,000, which statistic stays the same, and why?

<details>
<summary>Show answer</summary>

The median stays at 3. Increasing the largest observation leaves the order unchanged.

</details>

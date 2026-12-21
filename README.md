# Homework 3: Factory Scale Challenge

200 storybook illustrations (a child using their gift), Sana on Spot H100 Jobs, eu-north1.

- 4 groups of 50; g1 paused after 5 pictures and was cancelled; a replacement Job drew the other 45
- 200/200 pictures saved, 0 redrawn, original fingerprints unchanged
- Peak 3 Spot Jobs at once, 45.3 min from first submission to final result
- Cost $1.35: GPU $1.28 (Spot $2.10/h) + judge $0.07

**Judge:** the course judge (Gemma 3 27B) failed on every call with HTTP 400 ("roles must alternate"),
so I used the Module 2 judge (GLM-5.3-Flash). It hit "System is overloaded" (529) on many calls,
so I retried the missing ones in rounds with 2 parallel calls.

![Picture sheet](hw3-contact-sheet.png)

**Result:** 6 of 200 passed (3%), far below my 50% floor. Almost every rejection was the same:
Sana draws a small artist signature in the bottom-right corner, which the prompt can't prevent.
The judge didn't notice that all children look the same (compare Lukas and Elsa): the prompt has no name or gender,
and the worker uses a fixed seed. Possible solution for the next time: crop or inpaint the corner after generation,
and put the child's name or gender in the prompt.

| Rejected: k01 (signature-like scribble, bottom right) | Passed: k156 |
|---|---|
| <img src="hw3-k01-signature.png" width="380"> | <img src="hw3-k156-signature.png" width="380"> |



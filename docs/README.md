# DSA27 — Course Documentation

**Data Structures and Algorithms · هياكل البيانات والخوارزميات**
**CS2101** (AI) · **IS122** (Bioinformatics / Medical Informatics, Software Engineering)
Faculty of Computers and Information Sciences, Mansoura University — Fall 2026

---

## Start here

| | |
|---|---|
| **[Course Guide](course/00-course-guide.md)** | Which course *you* are registered in, how you are assessed, what fails you. Read this first. |
| **[Study Plan — 15 weeks](course/01-study-plan.md)** | Every week, its topic, and the file that grades it. |
| **[Coverage Matrix](course/02-coverage.md)** | Every topic the لائحة declares, and where this repository implements it. |
| **[Lecture 01 — Why This Course, and Why Python](lectures/01-why-this-course/lecture.md)** | The opening lecture, in full. |
| **[Lecture 02 — Complexity, and the Array](lectures/02-complexity-and-arrays/lecture.md)** | Big-O, measuring, the course `Array`, and the no-`list` storage rule. |
| **[Array Lab](https://helghareeb.github.io/DSA27/lectures/02-complexity-and-arrays/array-lab.html)** | Interactive (Lectures 02 and 04): step through inserting, removing, reversing and rotating in an array, watch every shift, and see a dynamic array double and copy. Offline copy: [`array-lab.html`](lectures/02-complexity-and-arrays/array-lab.html). |
| **[Lecture 03 — Recursion](lectures/03-recursion/lecture.md)** | The call stack, recurrences, recursion trees, and branching recursion. |
| **[Recursion Lab](https://helghareeb.github.io/DSA27/lectures/03-recursion/recursion-lab.html)** | Interactive: step through recursion, watch the call stack and the recursion tree, answer *what happens next?*, and see nine ways recursion goes wrong. Offline copy: [`recursion-lab.html`](lectures/03-recursion/recursion-lab.html). |
| **[Lecture 04 — Dynamic Arrays](lectures/04-dynamic-arrays/lecture.md)** | Growing by copying, why doubling works, and amortised analysis. |
| **[Lecture 05 — Linked Lists](lectures/05-linked-lists/lecture.md)** | Nodes and references, the traversal loop, and the mirror image of the array. |
| **[Linked List Lab](https://helghareeb.github.io/DSA27/lectures/05-linked-lists/linked-list-lab.html)** | Interactive: step through singly and doubly linked lists — insert at the front, middle and end, delete, find, reverse — watch every reference and link change, and see eight ways it goes wrong. Offline copy: [`linked-list-lab.html`](lectures/05-linked-lists/linked-list-lab.html). |
| **[Lecture 06 — Stacks](lectures/06-stacks/lecture.md)** | LIFO, two honest implementations, brackets, postfix and shunting-yard. |
| **[Stack Lab](https://helghareeb.github.io/DSA27/lectures/06-stacks/stack-lab.html)** | Interactive: step through push, pop and a resize, balanced brackets, postfix evaluation and shunting-yard, watch every stack grow and shrink, and see nine ways it goes wrong. Offline copy: [`stack-lab.html`](lectures/06-stacks/stack-lab.html). |
| **[Lecture 07 — Queues](lectures/07-queues/lecture.md)** | FIFO, the O(n) dequeue measured, the ring buffer, and a queue from two stacks. |
| **[Queue Lab](https://helghareeb.github.io/DSA27/lectures/07-queues/queue-lab.html)** | Interactive: step through the slow queue, the ring buffer (drawn as a ring), growing a ring, the linked queue and a queue from two stacks, watch head and tail wrap, and see ten ways it goes wrong. Offline copy: [`queue-lab.html`](lectures/07-queues/queue-lab.html). |
| **[Lecture 08 — Searching](lectures/08-searching/lecture.md)** | Linear and binary search, bounds, jump, exponential and interpolation search — measured. |
| **[Searching Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-08)** | Trace a binary-search miss and see how lower and upper bounds count duplicates. |
| **[Lecture 09 — Basic Sorting](lectures/09-sorting-basic/lecture.md)** | Bubble, selection and insertion sort taught one way on one list — idea, step, code, run, cost; counting sort and the n log n lower bound. |
| **[Sorting Lab](https://helghareeb.github.io/DSA27/lectures/09-sorting-basic/sorting-lab.html)** | Interactive: step through bubble, selection, insertion and counting sort line by line, watch the comparisons, the swaps and the inversions left, answer *what happens next?*, run each sort's common mistake, and see selection sort break a tie between two cards. Offline: open `lectures/09-sorting-basic/sorting-lab.html`. |
| **[Lecture 10 — Advanced Sorting](lectures/10-sorting-advanced/lecture.md)** | Merge sort, quicksort, and heap sort on one list. The handout ends with implementation notes. |
| **[Advanced Sorting Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-10)** | Trace merge sort, quicksort, and heap sort on the same six values. |
| **[Lecture 11 — Trees](lectures/11-trees/lecture.md)** | Binary search trees, the three-case delete, the four traversals, and height measured. |
| **[Tree Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-11)** | Trace the deletion of a node with two children and compare in-order with level-order traversal. |
| **[Lecture 12 — Heaps and Priority Queues](lectures/12-heaps/lecture.md)** | The array is the tree: sift-up, sift-down, build-heap in O(n), priority queues. |
| **[Heap and Priority Queue Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-12)** | Step through sift-up after a push and sift-down after a pop in a min-heap. |
| **[Lecture 13 — Hash Tables](lectures/13-hash-tables/lecture.md)** | Hashing, chaining against open addressing, tombstones, load factor and resizing. |
| **[Hash Table Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-13)** | Trace one collision using chaining and another using linear probing. |
| **[Lecture 14 — Graphs and Graph Searches](lectures/14-graphs/lecture.md)** | Adjacency list against matrix, BFS and DFS, components, cycles, topological sort. |
| **[Graph Search Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-14)** | Run BFS and DFS on the same graph and compare their discovery paths. |
| **[Lecture 15 — The Principles of Language Translation](lectures/15-language-translation/lecture.md)** | Tokens, grammar, recursive descent and the syntax tree — the capstone. |
| **[Language Translation Lab](https://helghareeb.github.io/DSA27/lectures/trace-lab.html#week-15)** | Step from characters to tokens, a syntax tree, and the final value. |
| **[The students' book](pdf/DSA27-Book.pdf)** | All fifteen lectures and the question bank with its answers, in one printable PDF. |
| **[Online quizzes, by lecture](https://helghareeb.github.io/en/quizzes/)** | Multiple choice with every answer explained, and written practice with marking points, for every lecture: [1](https://helghareeb.github.io/en/quizzes/dsa27/week-01/) · [2](https://helghareeb.github.io/en/quizzes/dsa27/week-02/) · [3](https://helghareeb.github.io/en/quizzes/dsa27/week-03/) · [4](https://helghareeb.github.io/en/quizzes/dsa27/week-04/) · [5](https://helghareeb.github.io/en/quizzes/dsa27/week-05/) · [6](https://helghareeb.github.io/en/quizzes/dsa27/week-06/) · [7](https://helghareeb.github.io/en/quizzes/dsa27/week-07/) · [8](https://helghareeb.github.io/en/quizzes/dsa27/week-08/) · [9](https://helghareeb.github.io/en/quizzes/dsa27/week-09/) · [10](https://helghareeb.github.io/en/quizzes/dsa27/week-10/) · [11](https://helghareeb.github.io/en/quizzes/dsa27/week-11/) · [12](https://helghareeb.github.io/en/quizzes/dsa27/week-12/) · [13](https://helghareeb.github.io/en/quizzes/dsa27/week-13/) · [14](https://helghareeb.github.io/en/quizzes/dsa27/week-14/) · [15](https://helghareeb.github.io/en/quizzes/dsa27/week-15/). |
| **[Midterm exam simulator](https://helghareeb.github.io/en/quizzes/dsa27/midterm/)** | Timed papers from Lectures 1–7, a new paper every time: [full midterm](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=full) · [exam format](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=format) · [half paper](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=half) · [sprint](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=sprint) · [explain-level challenge](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=why) · [my weak spots](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=weak) · [my mistakes](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#paper=wrongs) · [in Arabic](https://helghareeb.github.io/ar/quizzes/dsa27/midterm/). One lecture: [Lecture 1](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=1) · [Lecture 2](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=2) · [Lecture 3](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=3) · [Lecture 4](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=4) · [Lecture 5](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=5) · [Lecture 6](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=6) · [Lecture 7](https://helghareeb.github.io/en/quizzes/dsa27/midterm/#lecture=7). |
| **[Question bank](question-bank/)** | Practice for the final (30 marks MCQ + 30 marks written): every question type, worked answers, and four mock exams. |
| **[Worked solutions](../solutions/)** | Every exercise, lab and practice problem solved — read them only after you have tried. |
| **[Lab manual — weeks 1–15](labs/)** | Python for this course in weeks 1–3, then one lab per week building that week's structure in `dsa/`. Everything you need is in the repository. |
| **[Your program's regulations](course/regulations/)** | The bylaws, and what they say about this course. |
| **[Online quizzes](https://helghareeb.github.io/en/quizzes/)** | The weekly multiple-choice questions as interactive quizzes on the course website. |
| [Recorded lectures, 2019/2020](https://helghareeb.github.io/en/videos/dsa20/) | Earlier recordings of this course, to watch or download. |
| **[Links](links.md)** | WhatsApp channel, YouTube, course website, repository. |

## Printable PDFs

| Document | PDF |
|---|---|
| **The students' book** — lectures 1–15 + question bank with answers | [`DSA27-Book.pdf`](pdf/DSA27-Book.pdf) |
| **Lab manual** — labs 1–15 | [`DSA27-Lab-Manual.pdf`](pdf/DSA27-Lab-Manual.pdf) |
| Lecture 01 — handout (read this) | [`DSA27-L01-handout.pdf`](pdf/DSA27-L01-handout.pdf) |
| Lecture 01 — slides (presented) | [`DSA27-L01-slides.pdf`](pdf/DSA27-L01-slides.pdf) |
| Lecture 02 — handout (read this) | [`DSA27-L02-handout.pdf`](pdf/DSA27-L02-handout.pdf) |
| Lecture 02 — slides (presented) | [`DSA27-L02-slides.pdf`](pdf/DSA27-L02-slides.pdf) |
| Lecture 03 — handout (read this) | [`DSA27-L03-handout.pdf`](pdf/DSA27-L03-handout.pdf) |
| Lecture 03 — slides (presented) | [`DSA27-L03-slides.pdf`](pdf/DSA27-L03-slides.pdf) |
| Lecture 04 — handout (read this) | [`DSA27-L04-handout.pdf`](pdf/DSA27-L04-handout.pdf) |
| Lecture 04 — slides (presented) | [`DSA27-L04-slides.pdf`](pdf/DSA27-L04-slides.pdf) |
| Lecture 05 — handout (read this) | [`DSA27-L05-handout.pdf`](pdf/DSA27-L05-handout.pdf) |
| Lecture 05 — slides (presented) | [`DSA27-L05-slides.pdf`](pdf/DSA27-L05-slides.pdf) |
| Lecture 06 — handout (read this) | [`DSA27-L06-handout.pdf`](pdf/DSA27-L06-handout.pdf) |
| Lecture 06 — slides (presented) | [`DSA27-L06-slides.pdf`](pdf/DSA27-L06-slides.pdf) |
| Lecture 07 — handout (read this) | [`DSA27-L07-handout.pdf`](pdf/DSA27-L07-handout.pdf) |
| Lecture 07 — slides (presented) | [`DSA27-L07-slides.pdf`](pdf/DSA27-L07-slides.pdf) |
| Lecture 08 — handout (read this) | [`DSA27-L08-handout.pdf`](pdf/DSA27-L08-handout.pdf) |
| Lecture 08 — slides (presented) | [`DSA27-L08-slides.pdf`](pdf/DSA27-L08-slides.pdf) |
| Lecture 09 — handout (read this) | [`DSA27-L09-handout.pdf`](pdf/DSA27-L09-handout.pdf) |
| Lecture 09 — slides (presented) | [`DSA27-L09-slides.pdf`](pdf/DSA27-L09-slides.pdf) |
| Lecture 10 — handout (read this) | [`DSA27-L10-handout.pdf`](pdf/DSA27-L10-handout.pdf) |
| Lecture 10 — slides (presented) | [`DSA27-L10-slides.pdf`](pdf/DSA27-L10-slides.pdf) |
| Lecture 11 — handout (read this) | [`DSA27-L11-handout.pdf`](pdf/DSA27-L11-handout.pdf) |
| Lecture 11 — slides (presented) | [`DSA27-L11-slides.pdf`](pdf/DSA27-L11-slides.pdf) |
| Lecture 12 — handout (read this) | [`DSA27-L12-handout.pdf`](pdf/DSA27-L12-handout.pdf) |
| Lecture 12 — slides (presented) | [`DSA27-L12-slides.pdf`](pdf/DSA27-L12-slides.pdf) |
| Lecture 13 — handout (read this) | [`DSA27-L13-handout.pdf`](pdf/DSA27-L13-handout.pdf) |
| Lecture 13 — slides (presented) | [`DSA27-L13-slides.pdf`](pdf/DSA27-L13-slides.pdf) |
| Lecture 14 — handout (read this) | [`DSA27-L14-handout.pdf`](pdf/DSA27-L14-handout.pdf) |
| Lecture 14 — slides (presented) | [`DSA27-L14-slides.pdf`](pdf/DSA27-L14-slides.pdf) |
| Lecture 14 — study booklet (notes, 30 MCQ, 20 essay questions with answers) | [`DSA27-L14-booklet.pdf`](pdf/DSA27-L14-booklet.pdf) |
| Lecture 15 — handout (read this) | [`DSA27-L15-handout.pdf`](pdf/DSA27-L15-handout.pdf) |
| Lecture 15 — slides (presented) | [`DSA27-L15-slides.pdf`](pdf/DSA27-L15-slides.pdf) |
| Course guide | [`DSA27-Course-Guide.pdf`](pdf/DSA27-Course-Guide.pdf) |
| Study plan | [`DSA27-Study-Plan.pdf`](pdf/DSA27-Study-Plan.pdf) |
| Coverage matrix | [`DSA27-Coverage.pdf`](pdf/DSA27-Coverage.pdf) |
| Lab 01 — the interpreter, numbers, strings, lists | [`DSA27-Lab01.pdf`](pdf/DSA27-Lab01.pdf) |
| Lab 02 — control flow, functions, errors, modules | [`DSA27-Lab02.pdf`](pdf/DSA27-Lab02.pdf) |
| Lab 03 — data structures, classes, generators | [`DSA27-Lab03.pdf`](pdf/DSA27-Lab03.pdf) |
| Lab 04 — building a dynamic array | [`DSA27-Lab04.pdf`](pdf/DSA27-Lab04.pdf) |
| Lab 05 — building a linked list | [`DSA27-Lab05.pdf`](pdf/DSA27-Lab05.pdf) |
| Lab 06 — stacks, brackets and postfix | [`DSA27-Lab06.pdf`](pdf/DSA27-Lab06.pdf) |
| Lab 07 — queues and the ring buffer | [`DSA27-Lab07.pdf`](pdf/DSA27-Lab07.pdf) |
| Lab 08 — eight ways to search | [`DSA27-Lab08.pdf`](pdf/DSA27-Lab08.pdf) |
| Lab 09 — sorts you can watch | [`DSA27-Lab09.pdf`](pdf/DSA27-Lab09.pdf) |
| Lab 10 — divide, conquer, and a pivot | [`DSA27-Lab10.pdf`](pdf/DSA27-Lab10.pdf) |
| Lab 11 — trees and the four walks | [`DSA27-Lab11.pdf`](pdf/DSA27-Lab11.pdf) |
| Lab 12 — heaps and priority queues | [`DSA27-Lab12.pdf`](pdf/DSA27-Lab12.pdf) |
| Lab 13 — hash tables, twice | [`DSA27-Lab13.pdf`](pdf/DSA27-Lab13.pdf) |
| Lab 14 — graphs and the two searches | [`DSA27-Lab14.pdf`](pdf/DSA27-Lab14.pdf) |
| Lab 15 — a calculator, stage by stage | [`DSA27-Lab15.pdf`](pdf/DSA27-Lab15.pdf) |
| Lab manual — notes for TAs | [`DSA27-Lab-TA-Guide.pdf`](pdf/DSA27-Lab-TA-Guide.pdf) |
| Question bank — week 1 | [questions](pdf/DSA27-QB-Week01-Questions.pdf) · [answers](pdf/DSA27-QB-Week01-Answers.pdf) |
| Question bank — week 2 | [questions](pdf/DSA27-QB-Week02-Questions.pdf) · [answers](pdf/DSA27-QB-Week02-Answers.pdf) |
| Question bank — week 3 | [questions](pdf/DSA27-QB-Week03-Questions.pdf) · [answers](pdf/DSA27-QB-Week03-Answers.pdf) |
| Question bank — week 4 | [questions](pdf/DSA27-QB-Week04-Questions.pdf) · [answers](pdf/DSA27-QB-Week04-Answers.pdf) |
| Question bank — week 5 | [questions](pdf/DSA27-QB-Week05-Questions.pdf) · [answers](pdf/DSA27-QB-Week05-Answers.pdf) |
| Question bank — week 6 | [questions](pdf/DSA27-QB-Week06-Questions.pdf) · [answers](pdf/DSA27-QB-Week06-Answers.pdf) |
| Question bank — week 7 | [questions](pdf/DSA27-QB-Week07-Questions.pdf) · [answers](pdf/DSA27-QB-Week07-Answers.pdf) |
| Question bank — week 8 | [questions](pdf/DSA27-QB-Week08-Questions.pdf) · [answers](pdf/DSA27-QB-Week08-Answers.pdf) |
| Question bank — week 9 | [questions](pdf/DSA27-QB-Week09-Questions.pdf) · [answers](pdf/DSA27-QB-Week09-Answers.pdf) |
| Question bank — week 10 | [questions](pdf/DSA27-QB-Week10-Questions.pdf) · [answers](pdf/DSA27-QB-Week10-Answers.pdf) |
| Question bank — week 11 | [questions](pdf/DSA27-QB-Week11-Questions.pdf) · [answers](pdf/DSA27-QB-Week11-Answers.pdf) |
| Question bank — week 12 | [questions](pdf/DSA27-QB-Week12-Questions.pdf) · [answers](pdf/DSA27-QB-Week12-Answers.pdf) |
| Question bank — week 13 | [questions](pdf/DSA27-QB-Week13-Questions.pdf) · [answers](pdf/DSA27-QB-Week13-Answers.pdf) |
| Question bank — week 14 | [questions](pdf/DSA27-QB-Week14-Questions.pdf) · [answers](pdf/DSA27-QB-Week14-Answers.pdf) |
| Question bank — week 15 | [questions](pdf/DSA27-QB-Week15-Questions.pdf) · [answers](pdf/DSA27-QB-Week15-Answers.pdf) |
| Mock exam — weeks 1–3 | [`DSA27-QB-Mock-Exam-Weeks01-03.pdf`](pdf/DSA27-QB-Mock-Exam-Weeks01-03.pdf) |
| Mock exam — weeks 1–7 (midterm practice) | [`DSA27-QB-Mock-Exam-Weeks01-07.pdf`](pdf/DSA27-QB-Mock-Exam-Weeks01-07.pdf) |
| Mock exam B — weeks 1–7 (midterm practice, self-contained) | [`DSA27-QB-Mock-Exam-B-Weeks01-07.pdf`](pdf/DSA27-QB-Mock-Exam-B-Weeks01-07.pdf) · [answers](pdf/DSA27-QB-Mock-Exam-B-Weeks01-07-Answers.pdf) |
| Midterm exam, November 2026 (the paper as set) | [Model 1](question-bank/midterm-2026-11-model1.md) · [answers](question-bank/midterm-2026-11-model1-answers.md) · [Model 2](question-bank/midterm-2026-11-model2.md) · [answers](question-bank/midterm-2026-11-model2-answers.md) |
| Mock exam — weeks 1–15 (final practice) | [`DSA27-QB-Mock-Exam-Weeks01-15.pdf`](pdf/DSA27-QB-Mock-Exam-Weeks01-15.pdf) |
| DSA in your program | [`DSA27-DSA-In-Your-Program.pdf`](pdf/DSA27-DSA-In-Your-Program.pdf) |
| **Official bylaws** | [`course/regulations/`](course/regulations/) |

---

## The course in six lines

| | |
|---|---|
| Code | **CS2101** if you are in AI · **IS122** if you are in Bio or SWE |
| Hours | **3** credit hours — 2 lecture + 2 lab |
| Prerequisite | CS1002 (AI) · CS012 and MATH012 (Bio, SWE) |
| Level | **Sophomore / Level 2** |
| To pass | ≥ 60% overall **and** ≥ 30% of the final **and** ≥ 75% attendance |
| Weeks | **15** teaching weeks |

*Sources: AI 2020 p. 44 · Medical Informatics 2014 p. 35 · Software Engineering
2013 p. 38. Full detail in [the course guide](course/00-course-guide.md).*

> The 2026 faculty bylaw (CS201) **does not govern current students** — it
> applies from next year. See [the coverage matrix](course/02-coverage.md) for
> what changes.

---

## Do this before the next lecture

```powershell
git clone https://github.com/helghareeb/DSA27.git
cd DSA27
py -3.13 -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
pytest -m "not challenge"
```

All of those must pass. They check your machine, not your code.

---

## Layout

```
docs/
├── README.md                       this page
├── links.md                        channel, YouTube, repository
├── assets/                         QR code and images
├── pdf/                            built PDFs (committed)
├── course/
│   ├── 00-course-guide.md          syllabus and rules
│   ├── 01-study-plan.md            15 weeks
│   ├── 02-coverage.md              declared topic -> module -> test
│   └── regulations/                official bylaws (PDF) + extract
├── question-bank/
│   ├── README.md                   exam format, question types, how to use it
│   ├── weekNN-questions.md         one pair per week
│   ├── weekNN-answers.md
│   ├── mock-exam-weeks01-03.md     30 marks MCQ + 30 marks written
│   ├── mock-exam-weeks01-07.md     midterm practice
│   ├── mock-exam-b-weeks01-07.md   midterm practice, printed in full (+ -answers.md)
│   ├── midterm-2026-11-model{1,2}.md   the November 2026 midterm (+ -answers.md)
│   └── mock-exam-weeks01-15.md     final practice
├── labs/
│   ├── README.md                   the lab manual: how labs run
│   ├── lab01-python-basics.md      week 1
│   ├── lab02-control-flow-functions.md   week 2
│   ├── lab03-data-structures-classes.md  week 3
│   └── ta-guide.md                 notes for teaching assistants
└── lectures/
    ├── 01-why-this-course/
    │   ├── lecture.md              source of both L01 PDFs
    │   └── figures/                generated by tools/figures.py
    ├── 02-complexity-and-arrays/
    │   ├── lecture.md              source of both L02 PDFs
    │   └── figures/                generated by tools/figures_l02.py
    ├── 03-recursion/
    │   ├── lecture.md              source of both L03 PDFs
    │   └── figures/                generated by tools/figures_l03.py
    ├── 04-dynamic-arrays/
    │   ├── lecture.md              source of both L04 PDFs
    │   └── figures/                generated by tools/figures_l04.py
    ├── 05-linked-lists/
    │   ├── lecture.md              source of both L05 PDFs
    │   └── figures/                generated by tools/figures_l05.py
    ├── 06-stacks/
    │   ├── lecture.md              source of both L06 PDFs
    │   └── figures/                generated by tools/figures_l06.py
    ├── 07-queues/
    │   ├── lecture.md              source of both L07 PDFs
    │   └── figures/                generated by tools/figures_l07.py
    └── 08-searching/
        ├── lecture.md              source of both L08 PDFs
        └── figures/                generated by tools/figures_l08.py
```

Markdown is the source of truth. The PDFs in `docs/pdf/` and the images in
`figures/` are built from it — see [`tools/README.md`](../tools/README.md).

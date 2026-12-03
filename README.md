
# Smart Study Path Advisor: An Explainable AI System for Course Recommendation and Learning Sequence Planning

## Problem Context
Students often struggle to plan their academic sequence or select appropriate courses for a given semester due to a lack of knowledge about course prerequisites. Taking a course without completing its prerequisites may lead to academic failure, while an improper course sequence may extend the duration of their studies.

## Intended Users
university students who study AI major, and academic advisors

## Team Members
-  Zahra Al-Yaseen (ID: 4723266)
- Rawan Aljohani(ID:4622876)
- Retaj Munshi (ID: 4721156)
- Shouq Obaid Al-Jabri(ID: 4720632)
- Danah Hamdi Al-Jabri (ID: 7423419)

## Files Included
- `KB and Rules-4.pl`: Prolog file containing the knowledge base (courses, students, prerequisites) and academic advising rules.
- `search 2.pl`: Prolog file implementing **BFS** and **DFS** search algorithms for course sequence planning.
- `README.md`: Step-by-step instructions to run the project.
- `project report.pdf`: Full project report, diagrams, and output screenshots.

## How to Run the Code (SWISH Online)
1. Open the SWISH online editor in your browser: https://swish.swi-prolog.org/
2. Click on **Program** (under *Create a Program*) to open a blank editor.
3. Open either `KB and Rules-4.pl` or `search 2.pl`, copy all the code, and paste it into the **left code editor panel**.
4. Type any query in the **bottom-right query box** (`?-`) and click **Run!**.

## Sample Queries to Test

### 1. Academic Advising Queries (Use `KB and Rules-4.pl`)
- **Valid registration:**
  `?- advise(rawan, cs112).` -> Output: `rawan can register cs112`
- **Missing prerequisites (with explanation):**
  `?- advise(rawan, ai236).` -> Output: `rawan cannot register ai236 missing prerequisites [stat103, ai124]`
- **Course unlocking:**
  `?- unlocks(cs112, Unlockedcourse).` -> Output: `Unlockedcourse = ai124`
- **Eligible courses:**
  `?- canTake(shawq, Course).` -> Output: `Course = ai225 ; Course = ai337`
- **Missing prerequisite lookup:**
  `?- missingPrereq(zahra, ai113, X).` -> Output: `X = cs163`
- **Blocked courses:**
  `?- blocked(ritaj, X).` -> Output: `X = ai337 ; X = ai398`
- **Consistency check (conflict & valid):**
  `?- inconsistent(zahra, X).` -> Output: `X = ai337`
  `?- inconsistent(zahra, cs111).` -> Output: `false`
- **Unification example:**
  `?- course(C, Title, 3, 2) = course(cs163, 'Discrete Structures', Credit, Sem).` -> Output: `C = cs163, Title = 'Discrete Structures', Credit = 3, Sem = 2`
- **Unknown student / non-existent course (Edge Cases):**
  `?- advise(mem, cs112).` -> Output: `Unknown student mem`
  `?- advise(dana, math0).` -> Output: `math0 does not exist.`

### 2. Course Path Search Queries (Use `search 2.pl`)
- **Compare BFS and DFS:**
  `?- compare_search(s0, ai236).`
  -> Output: `BFS: path=[cs111,cs163,ai124,stat103,ai236] steps=4 expanded=11` and `DFS: path=[cs111,cs112,cs163,ai113,ai124,stat103,ai236] steps=6`
- **Breadth-First Search (BFS):**
  `?- bfs(s0, ai236, Path, Count).` -> Output: `Count = 11, Path = [cs111, cs163, ai124, stat103, ai236]`
- **Depth-First Search (DFS):**
  `?- dfs(s0, ai236, Path, Count).` -> Output: `Count = 6, Path = [cs111, cs112, cs163, ai113, ai124, stat103, ai236]`
- **Unreachable goal (Edge Case):**
  `?- compare_search(s0, math101).` -> Output: `No path from s0 to math101.`

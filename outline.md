---
layout: page
title: Outline
nav_order: 99
nav_exclude: false
---

Outline to Date
-----------------

1. Introduction. Turing Machines. Uncomputability.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe1-aug26.pdf)

1. Gödel's incompleteness. Classes P and NP. Reductions.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe2-aug31.pdf)

1. Cook-Levin Theorem. Classes EXP and NEXP.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe3-sep2.pdf)

1. Ladner's Theorem. Time hierarchy theorem. Oracle machines.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe4-sep7.pdf)

1. Limits of diagonalization. SPACE and NSPACE.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe5-sep9.pdf)

1. Quantified boolean formula is PSPACE-complete.
   (&#x1F4DD; no scribed notes.)

1. Savitch's theorem. Complement classes. NL = coNL.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe7-sep16.pdf)

1. Williams' theorem. Tree evaluation problem.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe8-sep21.pdf)

1. Alternating Turing machines. Fortnow's theorem.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe9-sep23.pdf)

1. Proof of Fortnow's theorem. Definition of non-uniform TMs.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe10-sep28.pdf)

1. Non-uniform hierarchy. NC. AC. P-completeness.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe11-sep30.pdf)
   
   (End of September.)

2. Probabilistic TMs. BPP. RP. ZPP.
   [&#x1F4DD; Scribed notes.](assets/pdf/cs6160-scribe12-oct7.pdf)

2. BPP in P/Poly.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe13-oct12.pdf)

2. Sipser–Gács–Lautemann Theorem. RL and BPL.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe14-oct14.pdf)

2. Interactive proofs. Graph non-isomorphism.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe15-oct19.pdf)

2. \#SATD. Arithmetization.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe16-oct21.pdf)

2. \#SATD in IP.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe17-oct26.pdf)

2. TQBF in IP.
   (&#x1F4DD; no scribed notes.)
   
   (End of October.)

2. AM. Set lower bound protocol.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe19-nov2.pdf)

2. Program checking.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe20-nov4.pdf)

2. PCP theorem.
   (&#x1F4DD; no scribed notes.)

2. Baby PCP theorem for QuadEqual.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe22-nov16.pdf)

2. Hardness of approximation, IndepSet.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe23-nov18.pdf)

3. AC0 lower bound. Håstad's switching lemma.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe24-nov23.pdf)

3. Natural proofs.
   (&#x1F4DD; no scribed notes.)

3. Expander graphs.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe26-dec2.pdf)

3. Sorting networks.
   [&#x1F4DD; Scribed notes](assets/pdf/cs6160-scribe27-dec7.pdf)


Tentative Outline
-----------------

The following outline is planned before the semester starts. 
As the course goes, we will post the exact topics.
See also the [longer version with references](#longer-outline).

1. Introduction. Computation models. DTIME and P.
   
1. NP, EXP, NEXP, co-NP.

1. Diagonalization, time hierarchy.

2. Space complexity, PSPACE, L, NL.

2. Savitch’s Theorem. NL = coNL.

2. Alternation. Polynomial hierarchy. 

2. Time vs Space vs Alternation. 

2. Circuits and formulas. Uniform. Time vs circuit size. Karp-Lipton Theorem. Branching programs. 

2. Randomness. Polynomial identity testing. ZPP, RP, BPP.

2. BPP and other classes.

2. Interaction. IP, AM, MA.

   (End of Sep)

3. IP = PSPACE

3. (Buffer)

3. Cryptography

3. PCP, hardness of approximation.

3. NP in PCP(poly(n), 1)

3. Derandomization. Pseudorandom generators.

3. Nisan-Wigderson PRG.

   (End of Oct)

4. Random walks, eigen values, expanders.UPATH in L.

4. Extractors.

4. Dinur’s Proof of PCP Theorem, 1


4. Dinur’s Proof of PCP Theorem, 2

4. (Buffer)

4. Communication complexity

4. Circuit lower bounds

4. Natural proofs

   (End of Nov)

5. #P

5. Toda’s Theorem


### Longer Outline

The following longer outline provides the materials of each lecture. 
[AB, xxx] denotes the chapter xxx of the Arora-Barak textbook, 
while [Sudan24, yyy] denotes the lecture yyy of the [Lecture Notes of Sudan 2024](https://drive.google.com/file/d/19OoErNeUziot3eVn7v7xp-R5mEsFTjrh/view?usp=drive_link).

1. Introduction. Computation models. DTIME and P.
   
   - [AB, Chapt 1] [Sudan24, Introduction, Complexity Goals and Methods (2021 Notes, 2024 addendum, video, scribe.zip, scribe.pdf)]

1. NP, EXP, NEXP, co-NP.
   
   - [AB, Chapt 2]

1. Diagonalization, time hierarchy.
   
   - [AB, Chapt 3] [Sudan24, Diagonalization, Time/Space Hierarchy, Relativization (Notes, video, scribe.tex, scribe.pdf)]

2. Space complexity, PSPACE, L, NL.
   
   - [AB, Chapt 4] [Sudan24, Space Complexity. PSPACE, L, NL. (2021 Notes - 1,2, video, scribe.tex, scibe.pdf) ]

2. Savitch’s Theorem. NL = coNL.
   
   - [AB, Chapt 4] [Sudan24, Savitch's Theorem. NL = CoNL. (2021 notes, video, scribe.zip, scribe.pdf) ]

2. Alternation. Polynomial hierarchy. 
   
   - [AB, Chapt 5] [Sudan24, Alternation. Time vs. Space vs. Alternation. Fortnow's theorem. (2021 Notes, video, scribe.tex, scribe.pdf), More on Alternation. Debates. Polynomial Hierarchy. IHA. Karp-Lipton theorem. (2021 Notes, video, scribe.tex, scribe.pdf) ]

2. Time vs Space vs Alternation. 
   
   - [AB, Chapt 5] [Sudan24, Alternation. Time vs. Space vs. Alternation. Fortnow's theorem. (2021 Notes, video, scribe.tex, scribe.pdf) ] [Williams25, https://arxiv.org/abs/2502.17779]   

2. Circuits and formulas. Uniform. Time vs circuit size. Karp-Lipton Theorem. Branching programs. 
   
   - [AB, Chapt 6] [Sudan24, Circuits and Formulas. Time vs Circuit Size. Branching Programs. Lower bounds counting+ (2021 Notes, video, scribe.zip, scribe.pdf), More on Alternation. Debates. Polynomial Hierarchy. IHA. Karp-Lipton theorem. (2021 Notes, video, scribe.tex, scribe.pdf)  ]

2. Randomness. Polynomial identity testing. ZPP, RP, BPP.
   
   - [AB, Chapt 6] [Sudan24, Randomness. Promise problems. Randomized complexity classes: ZPP, RP, coRP,BPP. (2021 Notes, video, scribe.zip, scribe.pdf) ]

2. BPP and other classes.
   
   - [AB, Chapt 7] [Sudan24, BPP contained in P/Poly. BPP contained in PH. (2021 Notes, video, scribe.tex, scribe.pdf) ]

2. Interaction. IP, AM, MA.
   
   - [AB, Chapt 8] [Sudan24, Interaction. IP, AM, MA. (2021 Notes, video, scribe.zip, scribe.pdf) ]

   (End of Sep)

3. IP = PSPACE
   
   - [AB, Chapt 8] [Sudan24, IP = PSPACE (2021 Notes, video, scribe.zip, scribe.pdf) ]

3. (Buffer)

3. Cryptography
   
   - [AB, Chapt 9]

3. PCP, hardness of approximation.
   
   - [AB, Chapt 10] [Sudan24, Probabilistically checkable proofs. Inapproximability. (2021 Notes, video, scribe.zip, scribe.pdf) ]

3. NP in PCP(poly(n), 1)
   
   - [AB, Chapt 10 ] [Sudan24, NP in PCP(poly(n),O(1)) (2021 Notes, video, scribe.zip, scribe.pdf) ]

3. Derandomization. Pseudorandom generators.
   
   - [AB, Chapt 20] [Sudan24, Derandomization: Introduction to some goals (2021 Notes, video, scribe.tex, scribe.pdf) ]

3. Nisan-Wigderson PRG.
   
   - [AB, Chapt 20] [Sudan24, The Nisan Wigderson Pseudorandom Generator (2021 Notes, video, scribe.zip, scribe.pdf) ]

   (End of Oct)

4. Random walks, eigen values, expanders.UPATH in L.
   
   - [AB, Chapt 21] 

4. Extractors.
   
   - [AB, Chapt 21] [Sudan24, Trevisan's Extractor (2021 Notes, video, scribe.zip, scribe.pdf) ]

4. Dinur’s Proof of PCP Theorem, 1
   
   - [AB, Chapt 20] [Sudan24, Dinur's proof of PCP theorem - 1 (2021 Notes, video, scribe.zip, scribe.pdf) ]


4. Dinur’s Proof of PCP Theorem, 2
   
   - [AB, Chapt 20] [Sudan24, Dinur's proof of PCP theorem - 2 (2021 Notes, video, scribe.tex, scribe.pdf) ]

4. (Buffer)

4. Communication complexity
   
   - [AB, Chapt 13]

4. Circuit lower bounds
   
   - [AB, Chapt 14] [Sudan24, Parity vs. AC^0. (2021 Notes, video, scribe.tex, scribe.pdf) ]

4. Natural proofs
   
   - [AB, Chapt 21]

   (End of Nov)

5. #P
   
   - [AB, Chapt 17] [Sudan24, Toda's Theorem: #P contains the PH (2021 Notes, video, scribe.tex, scribe.pdf) ]

5. Toda’s Theorem
   
   - [AB, Chapt 17] [Sudan24, Proof of Toda's theorem. (2021 Notes, video, scribe.zip, scribe.pdf) ]


<!-- HTML symbols: 
x1F4D6: open book
x1F3E0: house
x1F4DD: Memo
example: &#x1F4DD;
https://www.w3schools.com/charsets/ref_emoji_office.asp
-->

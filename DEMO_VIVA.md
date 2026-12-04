# Demo and viva
1. Open README and identify the team, system and exclusions.
2. Run `python3 05_Test_Automation/run_tests.py baseline`: show the fine boundary failures.
3. Open BUG-001 and compare the two formulas.
4. Run `python3 05_Test_Automation/run_tests.py final`: show 26 passes.
5. Run `python3 05_Test_Automation/run_tests.py mutant`: show the fourth-loan rejection test detecting the changed comparison.
6. Explain each technique using Techniques.md; show CSV expected versus actual results.
7. Show the Word report and GitHub repository after uploading it.

EP groups similar inputs. BVA probes limits. Decision tables combine conditions. State transitions check valid and invalid event sequences. Regression reruns previously failing cases. Mutation testing asks whether a deliberate source change is detected; this single-mutant experiment does not imply broad mutation coverage.

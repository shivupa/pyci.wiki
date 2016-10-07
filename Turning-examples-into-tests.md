From 2016-10-09.

1. extract molecules into separate files
2. combine calling methods (FCI, CISD, ...) into function taking molecule in separate file
    * this forms the basis for a test runner
3. have all methods uniformly return array of energies
4. test: compare 3 FCI/CISD implemetations: GAMESS/Psi4, pyscf, pyci
    * GAMESS/Psi4: put values into plain text files and read in during test
    * pyscf: compute at test time
5. test: compare ACI, ASCI, HBCI against data from papers
    * put values into plain text files and read in during test

- [ ] I am a checkbox
- [ ] I am another checkbox
- [x] I am a checked checkbox
- [] I am not a checkbox
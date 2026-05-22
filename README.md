IDENTIFICATION DIVISION.
       PROGRAM-ID. REPO-SELFHEAL.

       ENVIRONMENT DIVISION.
       CONFIGURATION SECTION.

       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01 REPO-PATH      PIC X(256).
       01 CMD            PIC X(512).
       01 RETURN-CODE    PIC S9(9) COMP.

       PROCEDURE DIVISION.
           DISPLAY "Enter repo path: ".
           ACCEPT REPO-PATH.

           STRING "cd " DELIMITED BY SIZE
                  REPO-PATH DELIMITED BY SPACE
                  " && git fetch --all" DELIMITED BY SIZE
                  INTO CMD
           END-STRING.

           CALL "SYSTEM" USING CMD
           GIVING RETURN-CODE.

           STRING "cd " DELIMITED BY SIZE
                  REPO-PATH DELIMITED BY SPACE
                  " && git reset --hard origin/main" DELIMITED BY SIZE
                  INTO CMD
           END-STRING.

           CALL "SYSTEM" USING CMD
           GIVING RETURN-CODE.

           DISPLAY "Self-Heal done.".
           STOP RUN.

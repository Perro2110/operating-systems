# Operating Systems

Shell scripts, C and Java programs from the Operating Systems course, second year of the BSc in Computer Science at the University of Ferrara.

An exam has three parts: a shell script, a C program on processes and pipes, and a Java program on threads. Most folders here follow that pattern.

## Contents

| Folders | What they hold |
|---|---|
| `Lezioe01`, `Lezione02`, `PostLezione01`, `PostLezione02` | first shell scripts, from the lessons and right after |
| `Simulazione01` to `Simulazione13` | mock exams |
| named after a date, such as `17_luglio_2020` | past exams |
| `PreEsameC`, `preesameUltimate`, `EsDomenica` and the others | last practice before the exam |

In the mock and past exams, `.sh` files are the shell part, `.c` files the C part and the `es` folder the Java part.

## Run

```bash
bash script.sh
gcc program.c -o program && ./program
javac -d bin es/src/*.java && java -cp bin App
```

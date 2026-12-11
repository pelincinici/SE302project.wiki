# Installation

## With the setup file (Windows)

1. Open the [Releases](https://github.com/pelincinici/SE302project/releases) page and download the setup file of the latest version.
2. Double-click the file and follow the steps.
3. Start the program from the Start menu: **Exam Scheduling System**.

The setup file has its own Java inside, so you do not need to install anything else. The program works without the Internet.

The setup file is for Windows, because the program is a Windows desktop application (NFR-2). On macOS or Linux, run the program from the source code (below).

> The setup file comes with version 1.0 (week 7). Until then, use the steps below.

## From the source code

You need **JDK 21 or newer**. Maven is not needed; the project has the Maven Wrapper.

Windows:

```
git clone https://github.com/pelincinici/SE302project.git
cd SE302project
.\mvnw.cmd javafx:run
```

macOS / Linux:

```
git clone https://github.com/pelincinici/SE302project.git
cd SE302project
sh mvnw javafx:run
```

Write `sh` at the start on macOS and Linux, because `mvnw` is not marked as executable in the repository.

The first start takes a few minutes, because Maven and JavaFX are downloaded.
To run the tests: `.\mvnw.cmd test` (Windows) or `sh mvnw test` (macOS / Linux).

In IntelliJ IDEA: File > Open > choose `pom.xml` > Open as Project. Then Maven tool window > Plugins > javafx > `javafx:run`.

## Sample files

The sample files given with the project are in `src/test/resources/sample/`:

- `sampleData_AllClassroomsAndTheirCapacities.csv`
- `sampleData_AllAttendanceLists.csv`

With these files, set the exam period to 10 days: every pair of sample courses shares students, so 5 days are not enough.

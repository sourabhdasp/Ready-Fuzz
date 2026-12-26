Command line used to find this crash:

C:\Users\soura\Desktop\Fuzzing\winafl\build64\bin\Release\afl-fuzz.exe -i C:\Users\soura\Desktop\Fuzzing\winafl\build64\seeds -o C:\Users\soura\Desktop\Fuzzing\winafl\build64\findings-final-smoke -D C:\Users\soura\Desktop\Fuzzing\DynamoRIO\DynamoRIO-Windows-11.92.20811\bin64 -w C:\Users\soura\Desktop\Fuzzing\winafl\build64\bin\Release\winafl.dll -t 20000 -- -coverage_module test.exe -target_module test.exe -target_method test_target -fuzz_iterations 1 -nargs 2 -- C:\Users\soura\Desktop\Fuzzing\winafl\build64\bin\Release\test.exe @@

If you can't reproduce a bug outside of afl-fuzz, be sure to set the same
memory limit. The limit used for this fuzzing session was 0 B.

Need a tool to minimize test cases before investigating the crashes or sending
them to a vendor? Check out the afl-tmin that comes with the fuzzer!

Found any cool bugs in open-source tools using afl-fuzz? If yes, please drop
me a mail at <lcamtuf@coredump.cx> once the issues are fixed - I'd love to
add your finds to the gallery at:

  http:\\lcamtuf.coredump.cx\afl\

Thanks :-)

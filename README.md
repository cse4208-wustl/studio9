# Studio 9

## Pointer to Class Member

In this studio, you will explore pointers to non-static class member variables, public static member functions that return them, pointers to member functions, and callable objects from the standard library that can be used to invoke member functions. Together, these exercises connect object-oriented and functional programming patterns in C++.

## Collaboration

You may complete this studio individually or in a small group.

## Reference

If you need a refresher on the environment setup steps from the previous studios, see [Studio 0](https://github.com/cse4208-wustl/studio0).

If you need the class structure from the previous studio, see [Studio 8](https://github.com/cse4208-wustl/studio8).

## Exercises

Record your answers in `ANSWERS.md` as you work. Include the names of everyone who worked on the studio in your first answer, and number your responses so they are easy to match to the exercises.

1. List the names of the people who worked together on this studio.

2. SSH into `shell.cec.wustl.edu` using your WUSTL Key credentials, then use `qlogin` to log into one of the Linux Lab machines and confirm that the version of `g++` there is correct, as you did in [Studio 0](https://github.com/cse4208-wustl/studio0).

   Clone your `studio9` repo and work inside that cloned directory.

   The repo already includes a `Makefile`. Update it as needed so it builds an executable named `studio9` from the source and header files in this repo.

   Copy the source (`.cpp`) and header (`.h`) files from your completed Studio 8 work into this repo and rename any of them as needed. For example, if you carried forward a file named `studio8.cpp`, rename it to `studio9.cpp`.

   Remove any contents from the program's `main` function except the statement at the end that returns a descriptively named symbol whose value is `0` to indicate success.

   Add a public member variable of type `std::string` to both the base and derived classes from the previous studio, and modify the default constructor of each class so that it initializes its member variable with the name of the class.

   Modify `main` so that it:

   - declares one object of the base class type and one object of the derived class type
   - declares a pointer to a `const std::string` member of the derived class that points to the string member declared in the derived class
   - declares a pointer to a `const std::string` member of the derived class that points to the string member declared in the base class
   - declares a pointer to a `const std::string` member of the base class that points to the string member declared in the base class
   - uses the first pointer with the derived-class object and prints the resulting string
   - uses the second pointer with the derived-class object and prints the resulting string
   - uses the third pointer with the base-class object and prints the resulting string

   Build and run your program. In your answers, show:

   - the output your program produced
   - the code for your program's `main` function

3. Modify your base and derived classes so that their string member variables are declared `private`, and try to build your program. It should fail because `main` should no longer be able to access those private data members directly.

   Then add a public `static` member function to each class that returns a pointer to a `const std::string` member of that class, and use those functions to initialize the pointers in `main`.

   Build and run your program again and confirm that it produces the same output as in the previous exercise. In your answers, show the modified statements in `main` that use the static member functions to initialize the pointers to members.

4. Make sure that the public member functions from the previous studio, not the static ones you just added, are `virtual` in both the base and derived classes and that each prints a statement indicating the class to which it belongs and the member function name.

   In `main`, replace the pointers to data members with three pointers to member functions:

   - a pointer to a base-class member function that points to the base-class member function
   - a pointer to a derived-class member function that points to the base-class member function
   - a pointer to a derived-class member function that points to the derived-class member function

   Modify the output statements in `main` so they reflect which pointer the function is invoked through. Then use them to invoke the member function they point to on the appropriate object:

   - use the base-class member-function pointer to invoke its member function on the base-class object
   - use the other two pointers to invoke their member functions on the derived-class object

   Build and run your program. In your answers, show:

   - the output the program produced
   - the modified statements in `main` that declare, initialize, and use the pointers to member functions

5. Modify your base and derived classes so that the public member functions you invoked through pointers to member functions in the previous exercise are not `virtual`.

   Build and run your program. In your answers, explain briefly how the output differed from the output produced in the previous exercise.

6. In `main`, replace the pointers to member functions from the previous exercise with callable objects based on the standard `function` template from the `<functional>` header. Initialize and use them to invoke the same member functions on the same objects as in the previous exercise.

   Build and run your program and confirm that it produces the same output as in the previous exercise. In your answers, show the modified statements in `main` that use the `function` template to declare and initialize the callable objects.

7. In `main`, replace the callable objects from the previous exercise with callable objects based on the standard `mem_fn` template from the `<functional>` header. Initialize and use them to invoke the same member functions on the same objects as in the previous exercise.

   Build and run your program and confirm that it produces the same output as in the previous exercise. In your answers, show the modified statements in `main` that use the `mem_fn` template to declare and initialize the callable objects.

## Deliverables

Commit and push all modified and added files, including `ANSWERS.md`, to the repo.

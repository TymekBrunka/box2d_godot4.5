#!/usr/bin/env python
from SCons.Script import Environment
from os import path
import sys
import subprocess

env = Environment()

subprocess.run(["cmake", "-S", ".", "-B", "build"
    f"-DCMAKE_C_COMPILER={env['CC']}"
])
print(dir(env))
print(env['CXXFLAGS'])

# Set the target path and name.
target_path = "project/bin/"
target_name = "libbox2d"

# Set the compiler and flags.
env.Append(CPPPATH=["src"])  # Add the src folder to the include path.
env.Append(CFLAGS=["-O0", "-g"])  # Make it a debug build.

# Use Clang on macOS.
if sys.platform == "darwin":
    env["CC"] = "clang"

# Add all C files in "src" folder as sources.
sources = env.Glob("src/*.c")

# Create a shared library.
library = env.SharedLibrary(
    target=path.join(target_path, target_name),
    source=sources,
)

# Set the library as the default target.
env.Default(library)

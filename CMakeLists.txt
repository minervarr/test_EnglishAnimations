# test_EnglishAnimations: checks of the Manim scenes workspace (educationEnglish).
# The scenes (a developer tool, not essential code) live here in educationEnglish/; the documentation in doc_EnglishAnimations.
# The original repository had NO tests ("No tests; nothing to build besides the videos"). The tests here are
# static smoke tests (syntax of the scene, shell syntax of render.sh, project metadata) that need no manim
# and no rendering, plus ONE optional test that imports the scene when manim is installed (skipped otherwise).
#
#   cmake -S test_EnglishAnimations -B build && ctest --test-dir build --output-on-failure
cmake_minimum_required(VERSION 3.22)
project(animations_tests VERSION 1.0.0 LANGUAGES NONE)

# The Manim project (educationEnglish) lives in THIS repository: src_EnglishAnimations has no code (see its ESSENCE.tex).
set(ANI_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc_EnglishAnimations" CACHE PATH
    "Path of the Animations documentation repository (doc_EnglishAnimations)")
get_filename_component(ANI_DOC_DIR "${ANI_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/educationEnglish/scenes/fibonacci.py")
  message(FATAL_ERROR "test_EnglishAnimations: educationEnglish/scenes/fibonacci.py is missing.")
endif()

find_package(Python3 REQUIRED COMPONENTS Interpreter)
enable_testing()

add_test(NAME animations_static
         COMMAND ${Python3_EXECUTABLE} -B ${CMAKE_CURRENT_SOURCE_DIR}/tests/static_check.py "${CMAKE_CURRENT_SOURCE_DIR}")

# Optional: needs manim in Python3_EXECUTABLE (e.g. a `uv sync` venv: -DPython3_EXECUTABLE=.../.venv/bin/python).
add_test(NAME animations_import_scene
         COMMAND ${Python3_EXECUTABLE} -B ${CMAKE_CURRENT_SOURCE_DIR}/tests/import_scene.py "${CMAKE_CURRENT_SOURCE_DIR}")
set_tests_properties(animations_import_scene PROPERTIES SKIP_RETURN_CODE 77)

# Behavior of render.sh with a fake `uv` (needs bash/xargs only): argument checks and the manim command line.
add_test(NAME animations_render_script
         COMMAND ${Python3_EXECUTABLE} -B ${CMAKE_CURRENT_SOURCE_DIR}/tests/render_sh.py
                 "${CMAKE_CURRENT_SOURCE_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/render_fake")

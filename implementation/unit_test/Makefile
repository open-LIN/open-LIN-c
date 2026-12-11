# Unit tests for open-LIN-c, run on a PC (no LIN hardware needed).
#   make -C implementation/unit_test        build and run the tests
#   make -C implementation/unit_test clean
#   make -C implementation/unit_test SANITIZE=1   with AddressSanitizer + UBSan
#   make -C implementation/unit_test coverage     tests + coverage report (needs gcovr)
# The tests use the configuration in open_lin_cfg.h.

LIB_DIR   := ../..
BUILD_DIR := build
CC        ?= gcc
CXX       ?= g++

WARN      := -Wall -Wextra -Werror
CFLAGS    += -std=c99 $(WARN) -I$(LIB_DIR)
# catch.hpp 1.x needs this on current glibc (SIGSTKSZ is no longer a constant)
CXXFLAGS  += -std=c++11 -Wall -DCATCH_CONFIG_NO_POSIX_SIGNALS -I$(LIB_DIR)

# make COVERAGE=1: line and branch coverage of the library, report with "make coverage"
ifeq ($(COVERAGE),1)
COV       := --coverage -fprofile-abs-path -O0
CFLAGS    += $(COV)
CXXFLAGS  += $(COV)
LDFLAGS   += --coverage
BUILD_DIR := build-coverage
endif

# make SANITIZE=1: AddressSanitizer + UndefinedBehaviorSanitizer, any finding fails the run
ifeq ($(SANITIZE),1)
SAN       := -fsanitize=address,undefined -fno-sanitize-recover=all -fno-omit-frame-pointer -g
CFLAGS    += $(SAN)
CXXFLAGS  += $(SAN)
LDFLAGS   += $(SAN)
BUILD_DIR := build-sanitize
endif

LIB_SRC   := $(wildcard $(LIB_DIR)/open_lin_*.c)
SIM_SRC   := open_lin_frame_winOS.c
TEST_SRC  := $(wildcard *.cpp)

OBJS := $(patsubst $(LIB_DIR)/%.c,$(BUILD_DIR)/%.o,$(LIB_SRC)) \
        $(patsubst %.c,$(BUILD_DIR)/%.o,$(SIM_SRC)) \
        $(patsubst %.cpp,$(BUILD_DIR)/%.o,$(TEST_SRC))

.PHONY: test clean coverage
test: $(BUILD_DIR)/open_lin_tests
	./$(BUILD_DIR)/open_lin_tests

$(BUILD_DIR)/open_lin_tests: $(OBJS)
	$(CXX) $^ $(LDFLAGS) -o $@

$(BUILD_DIR)/%.o: $(LIB_DIR)/%.c | $(BUILD_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD_DIR)/%.o: %.c | $(BUILD_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD_DIR)/%.o: %.cpp | $(BUILD_DIR)
	$(CXX) $(CXXFLAGS) -c $< -o $@

$(BUILD_DIR):
	mkdir -p $@

# gcovr options: library sources only, minimum line and branch coverage (CI fails below)
GCOVR      ?= gcovr
GCOVR_ARGS := -r $(LIB_DIR) --object-directory build-coverage --filter '.*/open_lin_[a-z_]*\.c$$' \
              --fail-under-line 90 --fail-under-branch 80

coverage:
	$(MAKE) COVERAGE=1 test
	mkdir -p coverage
	$(GCOVR) $(GCOVR_ARGS) --txt-metric line --txt coverage/summary.txt \
	         --markdown coverage/summary.md --html-details coverage/index.html
	cat coverage/summary.txt

clean:
	rm -rf build build-sanitize build-coverage coverage





# Compiler stuff
CXX = g++
CXXFLAGS = -Wall -Wextra -std=c++20
LDFLAGS = -Wl,-rpath,$(PWD)/SFML/SFML-3.0.2/lib/linux

# Directories
SRC_DIR = src
BUILD_DIR = build

# Target
TARGET = game

# Executable
EXEC = $(BUILD_DIR)/$(TARGET)

# Source and object files
SRCS = $(wildcard $(SRC_DIR)/*.cpp)
OBJS = $(SRCS:$(SRC_DIR)/%.cpp=$(BUILD_DIR)/%.o)

# SFML settings
SFML_DIR  = SFML/SFML-3.0.2
SFML_INC  = -I$(SFML_DIR)/include
SFML_LIB  = $(SFML_DIR)/lib/linux

# Static SFML libraries
SFML_LIBS = -lsfml-graphics -lsfml-window -lsfml-system


# Default target
all: $(EXEC)

# Link
$(EXEC): $(OBJS)
	$(CXX) $(OBJS) -L$(SFML_LIB) $(SFML_LIBS) $(LDFLAGS) -o $@

# Compile
$(BUILD_DIR)/%.o: $(SRC_DIR)/%.cpp
	mkdir -p $(BUILD_DIR)
	$(CXX) $(CXXFLAGS) $(SFML_INC) -c $< -o $@

# Clean
.PHONY: clean
clean:
	rm -rf $(BUILD_DIR)
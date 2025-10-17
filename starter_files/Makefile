prepare-project:
	mkdir -p build

clean:
	rm -rf build

release: prepare-project
	g++ -std=c++17 -Wall -Wextra -O2 -o build/search_server.exe main.cpp parse.cpp search_server.cpp

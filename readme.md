# ShelfSync — Small Business Inventory & Sales System

A C++ command-line inventory management application with a generated HTML/CSS browser dashboard.

## Data Structures Used
- **Linked List:** Manages dynamic store product inventory (`ProductNode`).
- **Stack (LIFO):** Tracks recent sales transactions for instant undo functionality.
- **Array & Insertion Sort:** Generates sorted low-stock alert reports.

## How to Compile & Run
1. Compile the program:
   g++ business.cpp -o business.exe
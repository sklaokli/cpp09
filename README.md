# cpp09

42 Bangkok C++98 Module 09 — practical STL container selection and algorithm design (`std::map`, `std::stack`, `std::vector`/`std::deque`).

## Exercises

| Exercise | Binary | Focus |
| :--- | :--- | :--- |
| `ex00/` | `btc` | Historical Bitcoin price lookup using `std::map` (`BitcoinExchange`) |
| `ex01/` | `RPN` | Reverse Polish Notation expression evaluator using `std::stack` |
| `ex02/` | `PmergeMe` | Ford–Johnson merge-insertion sort benchmarked across two STL containers |

## Build

```bash
cd ex00 && make && ./btc input.txt
cd ex01 && make && ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
cd ex02 && make && ./PmergeMe 3 5 9 7 4
```

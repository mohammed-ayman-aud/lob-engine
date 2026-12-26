# NASDAQ order book

This reads data from the NASDAQ TotalView-ITCH 5.0 feed and recreates the order book for all stocks. It also includes a matching engine to fill orders first by best price and then by oldest. It is written in C++20. I wanted to investigate how an exchange's data feed is converted into order books and how quickly I could do this.

## How it works

Data is mapped into memory and processed message-by-message to update an order book for each stock. Key components are in `include/lob/`:

- `itch.hpp` processes messages (without making copies) and verifies that they are of correct length. Malformed data produces an error rather than attempting to read beyond the end of a message.
- `book.hpp` represents the order book. For each price there is a list of orders (oldest first), and a separate hash map finds orders by their ID. Orders can therefore be canceled and filled in O(1) time.
- `matching.hpp` is used to match limit, market and immediate-or-cancel (IOC) orders.
- `pool.hpp` and `flat_map.hpp` provide an alternative to using `new` and `delete` and `std::unordered_map`.
- `spsc.hpp` provides a lock-free mechanism to enable two threads to be used.

## Results

I processed an entire day’s NASDAQ data (around 368 million messages, 12GB) on my laptop (i5-10210U, WSL2). The data is from January 30, 2019.

| | Messages/sec | p50 | p99 |
|---|---|---|---|
| Using pool and hash map | 1.22M | 615ns | 2,879ns |
| Using `new`/`delete` and `std::unordered_map` | 0.93M | 1,359ns | 7,231ns |

p50 indicates typical message processing times and p99 shows that 99% of messages were processed within this time. There was a 60% reduction in p99. For the matching engine, p99 was reduced from 1,327ns to 639ns for 5 million simulated operations.

Both versions completed processing with no orders remaining in the order book, as expected after the market closes.

## Testing

- A simple order book (`tools/ref_book.py`) produces exactly the same order book as the C++ version after processing 200,000 messages.
- The C++ version successfully processed 904,481 randomly generated inputs without crashing. After each input the whole order book was checked. Overall, 96.6% of lines in both the parser and order book code were covered.
- There are 44 unit test checks.

## Things I learned

- Two threads were slower than one (1.16M vs 1.22M messages/sec). Sending messages to a second thread cost more than it saved, so it would probably help if the first thread also performed some activity (for example, reading from a network socket).
- Real data uncovered a problem which my test data did not. The two-threaded version stored file positions using 32-bit values which ran out at 4GB. Consequently, it began reading from the wrong part of files partway through processing a day’s data. All my test files were smaller than this.
- Order IDs are issued sequentially by the exchange and I attempted to use each ID as its own hash value. However, this slowed processing by around 23 times, because some orders remained in the order book for the whole day and new order IDs kept colliding with them in the hash table.

## To run

```bash
cmake -S . -B build && cmake --build build -j
./build/unit_tests
python3 tools/gen_itch.py data/small.itch --messages 200000 --stocks 50
./build/replay data/small.itch
```

`tools/run_real_data.sh` downloads a real day’s NASDAQ data (requiring around 12GB of storage) and processes it. Raw results are in `results/`.

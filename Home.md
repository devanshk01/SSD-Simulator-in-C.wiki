# SSD Simulator Wiki

This wiki provides an in-depth explanation of the **SSD Simulator** implemented in `ssd.c` for the MC214 Operating Systems course. The simulator models a simplified Flash-based Solid State Drive (SSD) with three write strategies, garbage collection, and performance statistics.

---

## Table of Contents

1. Objective
2. SSD Structure
3. Initialization
4. Physical Operations
5. Write Strategies

   * Direct Write
   * Ideal Write
   * Logging Write
6. Mapping Tables
7. Garbage Collection & Wear Leveling
8. Logical Operations

   * Read
   * Write
   * Trim
9. State Dump & Statistics

   * dump() Output
   * stats() Output
10. Driver & Command-Line Options
11. Sample Run
12. Extensions & Customization

---

## Objective

Simulate a flash-based SSD to explore:

* Block- and page-level operations: erase, program (write), read
* Three different write paradigms: **Direct**, **Ideal**, and **Logging**
* Flash Translation Layer (FTL) mappings (forward and reverse)
* Garbage Collection (GC) with high/low water marks
* Performance metrics (operation counts and timing)

---

## SSD Structure

The core `SSD` struct tracks both configuration parameters and internal state:

```c
typedef struct {
  /* Config */
  int ssd_type, num_logical_pages;
  int num_blocks, pages_per_block;
  float block_erase_time, page_program_time, page_read_time;
  int gc_high_water_mark, gc_low_water_mark;
  int gc_trace, show_state;

  /* Physical state */
  int num_pages;
  int state[MAX_PAGES];      // STATE_INVALID, STATE_ERASED, STATE_VALID
  char data[MAX_PAGES];      // one byte per page

  /* GC bookkeeping */
  int current_page, current_block;
  int gc_count, gc_current_block;
  int gc_used_blocks[MAX_BLOCKS], live_count[MAX_BLOCKS];

  /* Mapping tables */
  int forward_map[MAX_PAGES]; // logical → physical
  int reverse_map[MAX_PAGES]; // physical → logical

  /* Wear & lifetime stats */
  int physical_erase_count[MAX_BLOCKS];
  int physical_read_count[MAX_BLOCKS];
  int physical_write_count[MAX_BLOCKS];
  int physical_erase_sum, physical_write_sum, physical_read_sum;
  
  /* Logical operation stats */
  int logical_write_sum, logical_read_sum, logical_trim_sum;
  int logical_write_fail_sum, logical_read_fail_sum, logical_trim_fail_sum;
} SSD;
```

---

## Initialization

`initialize_ssd()` sets up the SSD:

1. Stores parameters (type, page counts, timings, GC thresholds).
2. Marks all pages `STATE_INVALID` and clears data.
3. Resets GC and mapping tables to sentinel values.
4. Zeroes all statistical counters.

---

## Physical Operations

* **Erase a block** (`physical_erase`): sets all pages in a block to `STATE_ERASED`, clears data, increments erase counters.
* **Program a page** (`physical_program`): writes a byte to a page, marks it `STATE_VALID`, increments write counters.
* **Read a page** (`physical_read`): returns stored byte, increments read counters.

---

## Write Strategies

### Direct Write

`write_direct()` performs a read-modify-erase-program sequence on the target block:

1. Collects valid pages in block.
2. Erases entire block.
3. Rewrites preserved pages.
4. Programs new data at target page.
5. Updates both maps 1:1 (logical=physical).

### Ideal Write

`write_ideal()` directly calls `physical_program()` without erasure or copying. Suitable for infinite-erase media.

### Logging Write

`write_logging()` implements page-level logging:

1. Finds next free page via `get_cursor()` (wraps blocks, erases free ones).
2. Programs data to new page.
3. Updates forward/reverse maps.
4. Triggers GC if high water mark reached.

---

## Mapping Tables

* **Forward map**: `forward_map[logical] = physical` (or `-1` if invalid).
* **Reverse map**: `reverse_map[physical] = logical` (or `-1`).
* Enable O(1) lookups for translating logical page accesses.

---

## Garbage Collection & Wear Leveling

* **Trigger**: when in-use blocks ≥ `gc_high_water_mark`.
* **Process** (`garbage_collect`):

  1. Iterate blocks (skips current writer block).
  2. Identify live pages whose mapping still points here.
  3. Copy live pages (via `write_ssd`).
  4. Erase block.
  5. Stop when in-use ≤ `gc_low_water_mark`, record GC iteration.
* Wear leveling can be added by selecting blocks by erase count.

---

## Logical Operations

### Read

`read_ssd(address)`:

* Validates range/mapping.
* Uses `read_direct()` to return stored byte.
* Tracks success/fail stats.

### Write

`write_ssd(address, data)` dispatches to the chosen write strategy.

### Trim

`trim(address)` invalidates a logical page mapping (for TRIM support).

---

## State Dump & Statistics

### dump() Output

Displays:

1. FTL mapping: logical\:physical pairs.
2. Block layout: ASCII grid of page indices.
3. State line: i=invalid, E=erased, v=valid.
4. Data: shows character for valid pages.
5. Live: + if page is the current mapping target.

### stats() Output

```
Physical Operations Per Block
Erases  [counts...]  Sum
Writes  [counts...]  Sum
Reads   [counts...]  Sum
Logical Operation Sums
  Write count X (Y failed)
  Read count  X (Y failed)
  Trim count  X (Y failed)
Times
  Erase time  ...
  Write time  ...
  Read time   ...
  Total time  ...
```

Shows per-block and aggregate counts and estimated times.

---

## Driver & Command-Line Options

Compile:

```bash
gcc -o ssd_simulator ssd.c
```

Run options:

```
-s seed          RNG seed
-n num_cmds      Number of logical ops to simulate
-P X/Y/Z         %read/%write/%trim mix
-T [direct|log|ideal]
-l logical_pages
-B blocks
-p pages_per_block
-G high_water_mark
-g low_water_mark
-R read_time (per page)
-W write_time
-E erase_time
-J               Trace GC operations
-F               Show SSD state after each op
-S               Show final stats
```

---

## Sample Run

```bash
./ssd_simulator -s 123 -n 5 -P 0/100/0 -T log -l 10 -B 3 -p 4 -J -S
```

Produces a dump and GC trace for 5 writes, then prints stats.

---

## Extensions & Customization

* **Wear Leveling**: choose victim blocks by erase count.
* **Multi-threaded IO**: simulate concurrent operations.
* **Advanced GC**: priority-based cleaning or hot/cold separation.
* **Performance graphs**: log counters and plot with Python.

---

*Last updated: May 4, 2025*

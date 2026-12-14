[Software projects](../../) / Assembly

# Parity checks in MIPS32

Check a 12-bit codeword using four overlapping parity groups.

## Trace the algorithm

Open [Project1.asm](Project1.asm) in a MIPS simulator such as MARS. The data section lists the positions covered by each parity check. Each list ends with a sentinel value of -1.

Compare an all-zero word with one that has a single bit set at position 3. Position 3 appears in the first two groups, so changing it affects both checks. Step through the loops to see how the program chooses its final message.

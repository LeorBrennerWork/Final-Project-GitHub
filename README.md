# Simon 32/64 Block Cipher on FPGA

Hardware encryption and decryption for the Simon 32/64 lightweight block cipher (32-bit block, 64-bit key), written in both VHDL and Verilog and run on a Digilent Basys 3 board. A Python desktop app sends data to the board over UART and shows the result.

This was my final project for a B.Sc. in Electrical Engineering at the Jerusalem College of Technology.

## How it works

```mermaid
flowchart LR
    PC[Python app] -->|13 bytes| RX[UART receiver]
    RX --> GD[get_data]
    GD --> ENC[Encrypt core]
    GD --> DEC[Decrypt core]
    ENC --> MUX{Mode}
    DEC --> MUX
    MUX --> SD[send_data]
    SD --> TX[UART transmitter]
    TX -->|4 bytes| PC
```

1. The Python app sends 13 bytes over UART at 9600 baud: 1 mode byte (encrypt or decrypt), 8 key bytes and 4 data bytes.
2. `get_data` collects the bytes and starts the cipher.
3. The key schedule generates 32 round keys, and the data passes through 32 unrolled rounds. The decrypt module uses the same rounds with the keys in reverse order.
4. `send_data` returns the 4-byte result over UART, and the seven-segment display shows a message.

| File | Role |
| --- | --- |
| `simon_cipher_top_encrypt_decrypt` | Top level, selects encrypt or decrypt |
| `Simon_Cipher_Hierarchy_Encrypt` / `_Decrypt` | 32-round datapaths |
| `key_schedule_generator`, `sub_key_generator` | Round keys |
| `round` | One Simon round |
| `get_data`, `send_data` | Assemble and split the UART bytes |
| `uart_rxd_combine`, `uart_txd_combine` | UART receiver and transmitter |
| `seven_segment` | Display output |

## Results

Post-implementation figures from Vivado 2023.2, for the Artix-7 XC7A35T with a 100 MHz clock:

| | VHDL | Verilog |
| --- | --- | --- |
| Slice LUTs | 2,570 (12.4%) | 1,996 (9.6%) |
| Slice registers | 7,537 (18.1%) | 6,083 (14.6%) |
| Worst negative slack | 4.665 ns | 3.821 ns |
| Estimated on-chip power | 0.179 W | 0.158 W |

Both designs meet timing. The Verilog figures are from before a small fix to key loading in the decrypt module.

In simulation, the encrypt and decrypt cores in both languages match the published Simon 32/64 test vector:

| Key | Plaintext | Ciphertext |
| --- | --- | --- |
| `1918 1110 0908 0100` | `6565 6877` | `c69b e9bb` |

## Repository layout

- `VHDL Final/full_encrypt_decrypt`: VHDL source, testbench and constraints
- `Verilog Final/Verilog Full Cipher`: Verilog source, testbench and constraints
- `Python Code`: software version of the cipher, used while developing the hardware
- `Code drafts`: earlier versions
- `Written Reports`: project report and proposal

## Running it

**On the board**

1. Create a Vivado project for the Basys 3 (`xc7a35tcpg236-1`).
2. Add the source files and `full_cipher_uart.xdc` from the VHDL or Verilog folder. Leave out the testbench, `tmp.vhd` in the VHDL folder and `rxd_test.v` in the Verilog folder.
3. Set `simon_cipher_top_encrypt_decrypt` as the top module, then generate the bitstream and program the board.
4. Install the serial library with `pip install pyserial`.
5. In `simon_cipher.py`, in the same folder as the source, change `COM4` to your board's serial port in both places, then run the script.

**In simulation**

In ModelSim, change to the source folder and run `do simon_sim.do` (VHDL) or `do simon_sim_verilog.do` (Verilog). The script sends one request over the simulated UART and opens the waveforms.

## Known limitations

- **Repeated requests:** sending the same data and key twice in a row does not produce a second result, because the cipher only restarts when its input changes. The Python app avoids this by sending an all-zero block before each real one and discarding its result.
- **UART receive errors:** the receiver's sampling counter is not aligned to the start bit, so it sometimes samples close to a bit edge and a request can arrive corrupted.
- **First reply after reset:** the transmit line resets low instead of to the UART idle level (high), so the first reply after a reset can be misread.

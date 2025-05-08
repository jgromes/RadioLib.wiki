> [!NOTE]
> Users don't need to read any of this :)

## Developer diaries
_ This is a mostly unstructured collection of thoughts about the implementation of LoRaWAN in RadioLib._

- MAC commands are the center of this stack. Almost any change passes through the `execMacCommand()` function. The reason is two-fold:
  1. Code only needs to be updated in one place.
  2. All changes can easily be saved into the session buffer.
- The session buffer is effectively a complete set of MAC commands. These MAC commands can simply be copied into the session buffer whenever they occur. And restoring a session is simply a matter of executing a set of MAC commands (besides the frame counters).
- The Nonces buffer does not include the corresponding EUIs and keys in order to keep its size minimal. Rather, it includes a 16-bit checksum of them. The chances that a new set of EUIs and keys (if ever needed) would collide is negligibly small.
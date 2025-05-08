> [!NOTE]
> Users don't need to read any of this :)

## Developer diaries
_This is a mostly unstructured collection of thoughts about the implementation of LoRaWAN in RadioLib._

- MAC commands are the center of this stack. Almost any change passes through the `execMacCommand()` function. The reason is two-fold:
  1. Code only needs to be updated in one place.
  2. All changes can easily be saved into the session buffer.
- The session buffer is effectively a complete set of MAC commands. These MAC commands can simply be copied into the session buffer whenever they occur. And restoring a session is simply a matter of executing a set of MAC commands (besides the frame counters).
- The Nonces buffer does not include the corresponding EUIs and keys in order to keep its size minimal. Rather, it includes a 16-bit checksum of them. The chances that a new set of EUIs and keys (if ever needed) would collide is negligibly small.
- The LinkADRReq MAC command is pretty annoying. Basic operation on dynamic bands is straightforward (a single channel mask with some extra fields), but fixed bands or advanced use is hard. 
  1. On fixed bands, a block of ADR commands is quite likely to occur. For example, a first one may disable all channels while a second one enables just a single subband. 
  2. During verification, a set of ADR commands is sent to verify the specification.

  Processing these MAC commands one by one is guaranteed to result in lots of trouble, as an intermediate state may not be valid but the final state is. Instead, we decided to pre-process a block of ADR masks into one complete 96-bit channel mask (which is the maximum number of channels in RP002 1.0.4). As a result, it is quite easy to apply this mask and verify whether this results in a valid state or not. Hence the weird length of the internal LinkADRReq commands (14 bytes instead of the regular 5).
- Some MAC commands must be resent until a downlink is received. Hence, they include a flag to track whether they should persist. After an uplink, all non-persistent MAC commands can be cleared; after a downlink, all persistent MAC commands can be cleared.
While developing RadioLib, we occasionally encounter issues with the radio hardware itself. Usually, manufacturers of these chips publish so-called errata notes, where these known problems with the hardware are described. However, not even the manufacturer-published documetns are perfect, and sometimes RadioLib community finds issues that are not covered even by the errata notes. 

RadioLib development team always tries to report these issues directly to the chip manufacturers. This is not always easy as the manufacturers sometimes do not reply to these reports, or gate support by a minimum order quantity of thousands of chips. Because of that, we have started this Community Errata Page, to gather these known problems and tested workarounds.

## SX126x series

**1. Strong out-of-band signals cause receive sensitivity to drop**  
Originally reported in https://github.com/jgromes/RadioLib/issues/521

**2. After finishing CAD operation, the radio always returns to STBY_RC mode**  
Originally reported in https://github.com/jgromes/RadioLib/discussions/1533

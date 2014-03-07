##Version 1 - Beta##

* The internal `CONF_LOGGER` representation has been changed. There is not a synchronization between this table and effective. Effective is now dependent on the first. All loggers are registered in `CONF_LOGGERS`, so no insert to change the configuration, just update the logger.
* Error codes has changed. Some addition, some movements (I hope this will not happen again), and some deletions.
  * + LG0C3
  * + LG0P1
  * LG002 --> LG0P1
  * LG0C1 --> LG0C2
  * LG0C2 --> LG0C4
  * LG0E2 --> LG0E1
  * LG0E4 --> LG0E2
  * - LG0C3
  * - LGXE1
  * - LG0E3
  * - LG0E5

##Version 1 - Alpha##

This version contains the first set of features. For this reason this section is empty.

***

# [Wiki](home)

* [Features & characteristics](Features).
* [Installing the utility](Install).
  * [Install the utility from the sources](Install from sources)
* [Using the utility from another application](Usage).
* [Configuring the utility](Configuration).
  * [ER diagram] (ER-Diagram)
* [Running examples](Examples).
* [Error codes](Error-codes).
* [FAQs](FAQs).
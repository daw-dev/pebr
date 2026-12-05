# Snowflake
## High level overview

<v-clicks>

Hybrid between HP and EBR. 

To be **fast** it works as if it is EBR at the beginning;

To be **robust** and reduce memory usage, it *ejects* non-cooperative threads, if they exist, from active to quiescent state and individually protects each of their local pointers from reclamation (like HP).

Then the global epoch can be advanced and retied blocks be reclaimed, thereby guaranteeing robustness.

</v-clicks>
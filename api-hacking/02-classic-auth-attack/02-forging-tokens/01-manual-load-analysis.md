# Forging Tokens
When implemented correctly, tokens can be excellent for APIs to authenticate users and authorize them to access their resources. However if anything goes wrong when generating, processing or handling tokens they'll become our keys to the kingdom.

Tokes can be leaked, stolen and forged. APIs often use tokes as a form of authentication.

# Manual Load Analysis

To perform a manual load analysis, select the Sequencer module and choose the Manual Load tab. Click Load and provide the list of tokens you want to analyze. The more tokens you have in your sample, the better the results will be. Sequencer requires a minimum of 100 tokens to perform a basic analysis, which includes a bit-level analysis, or an automated analysis of the token converted to sets of bits. These sets of bits are then put through a series of tests involving compression, correlation, and spectral testing, as well as four tests based on the Federal Information Processing Standard (FIPS) 140-2 security requirements.
# KIET_AI_DebugChallenge

# Bugs
Bug 2 → Crash immediately: vocabulary is empty since all text tokens are letters, never digits

Bug 3 + 4 → Training runs but loss never decreases; accuracy stays near random (model gets zero-vector inputs and wrong gradients)

Bug 5 → Training looks successful, but during chat the bot always says "I don't understand" because threshold 0.95 is almost never reached

Bug 1 → Even after fixing bugs 2–5, the bot still refuses every response — students must find the config value 

The bugs are ordered by discovery difficulty, forcing students to debug in layers: crash → training failure → inference failure.

# Bugs Fixed
Bug 2: Fixed preprocessing issue (isdigit → isalnum) so vocabulary is built correctly.

Bug 3: Fixed one-hot encoding (0.0 → 1.0) so inputs are no longer empty.

Bug 4: Corrected tanh derivative (1 + h² → 1 − h²) so training works properly.

Bug 5: Reduced confidence threshold (0.95 → 0.3) so valid predictions are accepted.

Bug 1: Fixed inference logic so bot does not reject all responses.

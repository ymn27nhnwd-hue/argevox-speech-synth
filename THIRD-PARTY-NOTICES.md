# Third-party notices â€” source candidate, not a distribution clearance

S.A.M. reconstructed C engine: https://github.com/s-macke/SAM . Original software by Don't Ask Software; the port explicitly does not grant a conventional open-source licence. See the upstream README's License section. No permission to publicly redistribute the engine or its tables is implied by this package.

Local changes: compile the C sources as C++, declare shared constants and registers correctly, serialize engine calls, reset the output timing index between renders, free the previous render buffer, initialise unwritten samples to silence, bound output writes to 30 seconds, cap user text at 48 characters. Original synthesis tables and voice algorithms retained. Integration code, touchscreen graphics and project state implementation are original Argerax contributions.

MPC Plugin Builder SDK: https://github.com/inmusic-software/mpc-plugin-builder-sdk . Framework and generated scaffolding remain under the SDK's MIT licence and retain its copyright notices in their source headers.

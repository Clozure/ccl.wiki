## Register usage
The AArch64 ABI says that x18 is reserved for platform use.  Apparently you have to treat it as something that can get clobbered at any time.

https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms
https://stackoverflow.com/questions/71152539/consequence-of-violating-macoss-arm64-calling-convention

## Address space
CCL has often used absolute addressing to access some stuff in low memory. On the Mac with Apple silicon, we're not going to be able to do this.

> I also just ran across https://developer.apple.com/forums/thread/655950, which says "Modifying pagezero_size isn't a supportable option in the arm64 environment. arm64 code must be in an ASLR binary, which using a custom pagezero_size is incompatible with. An ASLR binary encodes signed pointers using a large random size along with the expected page zero size, and this combination is going to extend beyond the range of values covered in the lower 32-bits.”

If that’s the case, then that may be an exciting problem for an ARM64 port (well, an Apple silicon port in particular, I suppose). Maybe we give up on controlling low memory and burn a register to point at the necessary data.

## W^X page protection
On Macs with Apple silicon, W^X memory protection is always on.  We'll have to deal with that.
https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon



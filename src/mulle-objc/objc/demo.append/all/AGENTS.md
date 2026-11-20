## mulle-objc (Objective-C)

Not Apple ObjC. These are the differences that will bite:

- Factory methods (`+instance`, ...) instead of `-alloc`/`-init`/`-autorelease`.
  `-release` only in `-dealloc`. No bare `-alloc`/`-init`/`+new`; in `-init`
  also no `-autorelease`.
- No dot-syntax, no class properties, no `atomic`/`weak`/`strong`.
  `char *` that holds UTF-8 is named `<name>UTF8String`.
- Property-backed state: `@property` in `@interface`, no ivar. Other ivars in
  `@interface`, never in `@implementation`.
- Not available: blocks (`^`), `__bridge`, `@package`, `@import`, `@synthesize`,
  `nullable`, lightweight generics (`NSArray<...>`), class extensions.
  Use `BOOL`, not `bool`.

Full guide: `mulle-sde howto show objc/coder/objc-styleguide`

# C# Coding Style

This document defines the coding style guidelines for the ZEEV project. All contributions should follow these guidelines to maintain consistency across the codebase.

## General Principles

1. **Readability first** — Code is read more often than it is written
2. **Consistency** — Follow existing patterns in the codebase
3. **Simplicity** — Prefer simple, straightforward solutions
4. **Self-documenting** — Use meaningful names that explain intent

## Formatting

### Indentation

- Use **4 spaces** for indentation (no tabs)
- Allman style braces — each brace on its own line

```csharp
// ✅ Correct
if (condition)
{
    DoSomething();
}

// ❌ Incorrect
if (condition) {
    DoSomething();
}
```

### Line Length

- Keep lines under **120 characters** where practical
- Break long statements for readability

### Spacing

```csharp
// ✅ Correct
int x = 5;
if (x == 5)
var result = Method(arg1, arg2);

// ❌ Incorrect
int x=5;
if ( x==5 )
var result = Method( arg1,arg2 );
```

### Blank Lines

- No more than one consecutive blank line
- Blank line after closing brace (unless followed by another brace)
- Blank line before opening brace

```csharp
// ✅ Correct
if (condition)
{
    DoSomething();
}

// More code here...

// ❌ Incorrect
if (condition)
{
    DoSomething();
}
// No blank line
// More code here...
```

## Naming Conventions

### General Rules

| Element | Convention | Example |
|---------|-----------|---------|
| Namespace | PascalCase | `Blockcore.Features.Consensus` |
| Class/Struct | PascalCase | `BlockRepository` |
| Interface | `I` prefix + PascalCase | `IBlockRepository` |
| Method | PascalCase | `GetBlock()` |
| Property | PascalCase | `BlockHeight` |
| Field (private) | camelCase | `blockHeight` |
| Field (public) | PascalCase | `BlockHeight` |
| Parameter | camelCase | `blockHash` |
| Local variable | camelCase | `blockCount` |
| Constant | PascalCase | `MaxBlockSize` |
| Enum | PascalCase | `NetworkType` |
| Enum value | PascalCase | `MainNet` |

### Specific Rules

```csharp
// ✅ Correct
private readonly int maxBlockSize;  // private field: camelCase, readonly
public int MaxBlockSize { get; }    // public property: PascalCase
static readonly string DefaultPath; // static readonly: static before readonly

// ❌ Incorrect
private int _maxBlockSize;          // Don't use underscore prefix
private readonly static string X;   // Wrong order: should be static readonly
```

### Async Methods

Suffix async methods with `Async`:

```csharp
public async Task<Block> GetBlockAsync(uint256 hash)
{
    // ...
}
```

### Extension Classes

Suffix extension classes with `Extensions`:

```csharp
public static class StringExtensions
{
    public static bool IsNullOrEmpty(this string value) => string.IsNullOrEmpty(value);
}
```

## Type Usage

### var Keyword

Use `var` only when the type is obvious:

```csharp
// ✅ Correct
var stream = new FileStream(path, FileMode.Open);  // Type is obvious
var list = new List<Block>();                       // Type is obvious

// ❌ Incorrect
var result = GetData();  // Type is not obvious
var x = 5;               // Use explicit type for primitives
```

### Language Keywords

Use C# keywords instead of .NET types:

```csharp
// ✅ Correct
int count = 0;
string name = "ZEEV";
object obj = null;

// ❌ Incorrect
Int32 count = 0;
String name = "ZEEV";
Object obj = null;
```

## Visibility

Always specify visibility explicitly:

```csharp
// ✅ Correct
public class BlockRepository
{
    private readonly ILogger logger;
    protected internal virtual void Initialize() { }
}

// ❌ Incorrect
class BlockRepository  // Missing 'public'
{
    readonly ILogger logger;  // Missing 'private'
}
```

## Member Ordering

Order members within a class as follows:

1. Constants and static fields
2. Instance fields
3. Constructors
4. Properties
5. Methods (public, then protected, then private)
6. Nested types

```csharp
public class BlockRepository
{
    // 1. Constants
    public const int MaxBlocks = 1000;
    
    // 2. Static fields
    private static readonly object SyncRoot = new object();
    
    // 3. Instance fields
    private readonly ILogger logger;
    private readonly IDatabase database;
    
    // 4. Constructors
    public BlockRepository(ILogger logger, IDatabase database)
    {
        this.logger = logger;
        this.database = database;
    }
    
    // 5. Properties
    public int BlockCount { get; private set; }
    
    // 6. Methods
    public Block GetBlock(uint256 hash) { }
    protected virtual void OnBlockAdded(Block block) { }
    private void ValidateBlock(Block block) { }
    
    // 7. Nested types
    private class BlockCache { }
}
```

## Using Statements

- Place using statements outside namespace
- Sort alphabetically
- Place `System.*` namespaces first

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

using Microsoft.Extensions.Logging;
using NBitcoin;

namespace Blockcore.Features.Consensus
{
    // ...
}
```

## This Keyword

Always use `this.` for instance members:

```csharp
// ✅ Correct
public class BlockRepository
{
    private readonly ILogger logger;
    
    public void Initialize()
    {
        this.logger.LogInformation("Initializing...");
    }
}

// ❌ Incorrect
public class BlockRepository
{
    private readonly ILogger logger;
    
    public void Initialize()
    {
        logger.LogInformation("Initializing...");  // Missing 'this.'
    }
}
```

## Properties

Use auto-properties when possible:

```csharp
// ✅ Correct
public int BlockHeight { get; set; }
public int BlockHeight { get; private set; }

// ❌ Incorrect (unnecessary backing field)
private int blockHeight;
public int BlockHeight
{
    get { return this.blockHeight; }
    set { this.blockHeight = value; }
}
```

## Boolean Expressions

Use parentheses for complex expressions:

```csharp
// ✅ Correct
if ((x > 5) && y && z.IsValid() && ((a + b) > c))
{
    // ...
}

// ❌ Incorrect (unclear precedence)
if (x > 5 && y && z.IsValid() && a + b > c)
{
    // ...
}
```

## Null Checking

Use pattern matching for null checks:

```csharp
// ✅ Correct
if (block is null)
    throw new ArgumentNullException(nameof(block));

if (block is not null)
{
    ProcessBlock(block);
}

// Also acceptable
Guard.NotNull(block, nameof(block));
```

## String Handling

Use `nameof()` instead of string literals:

```csharp
// ✅ Correct
throw new ArgumentNullException(nameof(block));
logger.LogInformation($"Processing block {nameof(block)}");

// ❌ Incorrect
throw new ArgumentNullException("block");
```

## Comments

### XML Documentation

Use XML comments for public API:

```csharp
/// <summary>
/// Gets a block by its hash.
/// </summary>
/// <param name="hash">The hash of the block to retrieve.</param>
/// <returns>The block if found; otherwise, <c>null</c>.</returns>
/// <exception cref="ArgumentNullException">Thrown when <paramref name="hash"/> is <c>null</c>.</exception>
public Block GetBlock(uint256 hash)
{
    // ...
}
```

### Inline Comments

Use inline comments sparingly — only for non-obvious logic:

```csharp
// ✅ Good comment — explains WHY
// Falcon signatures are larger than ECDSA, so we need extra space
var bufferSize = 1680;

// ❌ Bad comment — explains WHAT (code should be self-documenting)
// Set x to 5
int x = 5;
```

## Error Handling

### Exceptions

- Use specific exception types
- Include meaningful messages
- Use `nameof()` for parameter names

```csharp
// ✅ Correct
if (block is null)
    throw new ArgumentNullException(nameof(block));

if (block.Height < 0)
    throw new ArgumentException("Block height cannot be negative", nameof(block));

// ❌ Incorrect
if (block is null)
    throw new Exception("Block is null");  // Too generic
```

### Try-Catch

- Catch specific exceptions
- Don't swallow exceptions silently
- Log or rethrow appropriately

```csharp
// ✅ Correct
try
{
    await this.repository.SaveBlockAsync(block);
}
catch (IOException ex)
{
    this.logger.LogError(ex, "Failed to save block {0}", block.Hash);
    throw;
}

// ❌ Incorrect
try
{
    await this.repository.SaveBlockAsync(block);
}
catch (Exception)
{
    // Swallowed! No logging, no rethrow
}
```

## File Organization

### One Type Per File

Each file should contain one type (class, interface, enum, struct):

```
BlockRepository.cs        // Contains BlockRepository class
IBlockRepository.cs       // Contains IBlockRepository interface
```

**Exceptions:**
- Small related POCO classes
- Nested types used only by the hosting type

### File Naming

- File name matches the type name
- Use PascalCase

```
✅ BlockRepository.cs
✅ IBlockRepository.cs
✅ NetworkType.cs

❌ blockRepository.cs
❌ block_repository.cs
```

## Testing

### Test Naming

Follow the pattern: `MethodName_GivenContext_ExpectedOutcome`

```csharp
[Fact]
public void GetBlock_WithValidHash_ReturnsBlock()
{
    // ...
}

[Fact]
public void GetBlock_WithNullHash_ThrowsArgumentNullException()
{
    // ...
}
```

### Test Structure

Use Arrange-Act-Assert pattern:

```csharp
[Fact]
public void GetBlock_WithValidHash_ReturnsBlock()
{
    // Arrange
    var repository = CreateRepository();
    var expectedBlock = CreateTestBlock();
    repository.SaveBlock(expectedBlock);

    // Act
    var actualBlock = repository.GetBlock(expectedBlock.Hash);

    // Assert
    Assert.NotNull(actualBlock);
    Assert.Equal(expectedBlock.Hash, actualBlock.Hash);
}
```

## EditorConfig

The project includes an `.editorconfig` file that enforces these rules automatically in supported editors (Visual Studio, Rider, VS Code).

## Summary

| Rule | Guideline |
|------|-----------|
| Indentation | 4 spaces, no tabs |
| Braces | Allman style |
| Naming | PascalCase for public, camelCase for private |
| var | Only when type is obvious |
| this. | Always for instance members |
| Visibility | Always explicit |
| Comments | XML for public API, inline only for "why" |
| Null checks | Pattern matching or Guard |
| Exceptions | Specific types, meaningful messages |

## Related Documentation

- [Contributing](./contributing.md) — How to contribute
- [Testing Guidelines](./testing-guidelines.md) — Testing standards

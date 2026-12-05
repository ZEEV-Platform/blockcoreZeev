# Testing Guidelines

This document provides guidelines for writing tests in the ZEEV project.

## Testing Framework

| Component | Technology |
|-----------|-----------|
| Test Framework | xUnit v3 |
| Mocking | Moq |
| Assertions | xUnit Assert |
| Test Categories | Unit Tests, Integration Tests |

## Test Project Structure

```
src/
├── Blockcore/                      # Main project
├── Blockcore.Tests/                # Unit tests for Blockcore
├── TESTZEEV/                       # ZEEV-specific tests
├── TESTZEEVTPS/                    # TPS benchmarking
├── TESTFalcon/                     # Falcon cryptography tests
└── TESTHandshake/                  # PoW HandShake tests
```

## Test Naming Convention

Use the pattern: `MethodName_GivenContext_ExpectedOutcome`

```csharp
// ✅ Good names
[Fact]
public void GetBlock_WithValidHash_ReturnsBlock()

[Fact]
public void GetBlock_WithNullHash_ThrowsArgumentNullException()

[Fact]
public void ValidateTransaction_WithExpiredLockTime_ReturnsFalse()

// ❌ Bad names
[Fact]
public void Test1()

[Fact]
public void TestGetBlock()

[Fact]
public void GetBlockTest()
```

## Test Structure (AAA Pattern)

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

## Unit Tests

### What to Test

- ✅ Public methods
- ✅ Protected methods
- ✅ Internal methods (if testable)
- ✅ Edge cases and boundary conditions
- ✅ Error conditions
- ❌ Private methods (test through public API)
- ❌ Simple getters/setters without logic

### Example Unit Test

```csharp
public class BlockRepositoryTests
{
    private readonly Mock<IDatabase> _databaseMock;
    private readonly BlockRepository _repository;

    public BlockRepositoryTests()
    {
        _databaseMock = new Mock<IDatabase>();
        _repository = new BlockRepository(_databaseMock.Object);
    }

    [Fact]
    public void GetBlock_WithValidHash_ReturnsBlock()
    {
        // Arrange
        var hash = uint256.Parse("0000000000000000000000000000000000000000000000000000000000000001");
        var expectedBlock = new Block { Hash = hash };
        _databaseMock.Setup(db => db.Get<Block>(hash.ToString()))
                     .Returns(expectedBlock);

        // Act
        var result = _repository.GetBlock(hash);

        // Assert
        Assert.NotNull(result);
        Assert.Equal(hash, result.Hash);
    }

    [Fact]
    public void GetBlock_WithNullHash_ThrowsArgumentNullException()
    {
        // Act & Assert
        Assert.Throws<ArgumentNullException>(() => _repository.GetBlock(null));
    }

    [Fact]
    public void GetBlock_WithNonExistentHash_ReturnsNull()
    {
        // Arrange
        var hash = uint256.Parse("0000000000000000000000000000000000000000000000000000000000000001");
        _databaseMock.Setup(db => db.Get<Block>(hash.ToString()))
                     .Returns((Block)null);

        // Act
        var result = _repository.GetBlock(hash);

        // Assert
        Assert.Null(result);
    }
}
```

## Testing Abstract Classes

Create a test stub for abstract classes:

```csharp
public abstract class BaseRepository
{
    protected abstract string GetConnectionString();
    public string Connection => GetConnectionString();
}

public class BaseRepositoryTests
{
    [Fact]
    public void Connection_ReturnsConnectionString()
    {
        // Arrange
        var stub = new TestRepository();

        // Act
        var result = stub.Connection;

        // Assert
        Assert.Equal("test-connection", result);
    }

    private class TestRepository : BaseRepository
    {
        protected override string GetConnectionString() => "test-connection";
    }
}
```

## Testing with Mocks

### Basic Mocking

```csharp
// Create mock
var mock = new Mock<IService>();

// Setup return value
mock.Setup(s => s.GetData()).Returns("test data");

// Setup with parameters
mock.Setup(s => s.Process(It.IsAny<int>())).Returns(true);

// Verify call
mock.Verify(s => s.Process(42), Times.Once);
```

### Mocking Exceptions

```csharp
mock.Setup(s => s.Process(It.IsAny<int>()))
    .Throws<InvalidOperationException>();
```

### Mocking Async Methods

```csharp
mock.Setup(s => s.GetDataAsync())
    .ReturnsAsync("test data");

mock.Setup(s => s.ProcessAsync(It.IsAny<int>()))
    .ThrowsAsync(new InvalidOperationException());
```

## Integration Tests

Integration tests verify that components work together correctly.

### When to Use Integration Tests

- Database operations
- Network communication
- File system operations
- End-to-end workflows

### Example Integration Test

```csharp
[Fact]
public async Task BlockStore_SaveAndRetrieve_RoundTrips()
{
    // Arrange
    var dataDir = Path.Combine(Path.GetTempPath(), Guid.NewGuid().ToString());
    try
    {
        var node = await CreateTestNode(dataDir);
        var block = CreateTestBlock();

        // Act
        await node.BlockStore.SaveBlockAsync(block);
        var retrieved = await node.BlockStore.GetBlockAsync(block.Hash);

        // Assert
        Assert.NotNull(retrieved);
        Assert.Equal(block.Hash, retrieved.Hash);
    }
    finally
    {
        Directory.Delete(dataDir, true);
    }
}
```

## Test Categories

Use traits to categorize tests:

```csharp
[Fact]
[Trait("Category", "Slow")]
public void ComplexCalculation_TakesLongTime()
{
    // ...
}

[Fact]
[Trait("Category", "Network")]
public void PeerConnection_EstablishesSuccessfully()
{
    // ...
}
```

Run specific categories:

```bash
dotnet test --filter "Category=Slow"
dotnet test --filter "Category!=Slow"
```

## Test Data

### Test Data Builders

Use builders for complex test objects:

```csharp
public class BlockBuilder
{
    private uint256 _hash = uint256.One;
    private int _height = 1;
    private List<Transaction> _transactions = new();

    public BlockBuilder WithHash(uint256 hash)
    {
        _hash = hash;
        return this;
    }

    public BlockBuilder WithHeight(int height)
    {
        _height = height;
        return this;
    }

    public BlockBuilder WithTransaction(Transaction tx)
    {
        _transactions.Add(tx);
        return this;
    }

    public Block Build()
    {
        return new Block
        {
            Hash = _hash,
            Height = _height,
            Transactions = _transactions
        };
    }
}

// Usage
var block = new BlockBuilder()
    .WithHeight(100)
    .WithTransaction(CreateTestTransaction())
    .Build();
```

## Common Assertions

```csharp
// Equality
Assert.Equal(expected, actual);
Assert.NotEqual(unexpected, actual);

// Null checks
Assert.NotNull(result);
Assert.Null(result);

// Boolean
Assert.True(condition);
Assert.False(condition);

// Collections
Assert.Contains(item, collection);
Assert.DoesNotContain(item, collection);
Assert.Empty(collection);
Assert.NotEmpty(collection);
Assert.Single(collection);

// Exceptions
Assert.Throws<ArgumentNullException>(() => Method(null));
Assert.ThrowsAsync<InvalidOperationException>(async () => await MethodAsync());

// String
Assert.Contains("substring", actual);
Assert.StartsWith("prefix", actual);
Assert.EndsWith("suffix", actual);
```

## Running Tests

### Command Line

```bash
# All tests
dotnet test

# Specific project
dotnet test src/Blockcore.Tests/Blockcore.Tests.csproj

# Filter by name
dotnet test --filter "FullyQualifiedName~BlockRepository"

# Filter by category
dotnet test --filter "Category!=Slow"

# With coverage
dotnet test --collect:"XPlat Code Coverage"
```

### Visual Studio

- Use Test Explorer to run/debug tests
- Right-click test → Run/Debug Selected Tests
- Use filters to run specific tests

## Code Coverage

Aim for high code coverage on critical paths:

| Component | Target Coverage |
|-----------|:--------------:|
| Consensus rules | >90% |
| Cryptography | >95% |
| Wallet | >85% |
| Network | >80% |
| API | >75% |

## Tips

1. **Test one thing per test** — Each test should verify one behavior
2. **Keep tests independent** — Tests should not depend on each other
3. **Use meaningful names** — Test names should describe the scenario
4. **Arrange-Act-Assert** — Follow the AAA pattern consistently
5. **Don't test implementation** — Test behavior, not internals
6. **Mock external dependencies** — Isolate the code under test
7. **Test edge cases** — Null, empty, boundary values
8. **Keep tests simple** — Complex tests are hard to maintain

## Related Documentation

- [Coding Style](./coding-style.md) — Code formatting conventions
- [Contributing](./contributing.md) — How to contribute

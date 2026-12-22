# Chesslib
### A Lightweight, High-Performance Java Chess Library

[![JitPack](https://jitpack.io/v/bhlangonijr/chesslib.svg)](https://jitpack.io/#bhlangonijr/chesslib)
![Build Status](https://github.com/bhlangonijr/chesslib/actions/workflows/maven.yml/badge.svg)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

**Chesslib** is a clean, efficient Java library for legal move generation, position validation, and PGN/FEN parsing. It is designed for developers who need a robust engine backbone with high-speed performance and a low memory footprint.

Whether you are building a chess UI, a server-side validator, or a full-strength engine, Chesslib provides the tools you need.

---

## Quick Start

### Installation

Add the JitPack repository and the dependency to your project build file.

#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.bhlangonijr</groupId>
    <artifactId>chesslib</artifactId>
    <version>1.3.7</version>
</dependency>

```

#### Gradle

```groovy
repositories { maven { url 'https://jitpack.io' } }
dependencies { implementation 'com.github.bhlangonijr:chesslib:1.3.7' }

```

### Hello World: Making Moves

```java
import com.github.bhlangonijr.chesslib.*;

public class Main {
    public static void main(String[] args) {
        // Create a new board in the starting position
        Board board = new Board();

        // Make a move using SAN (Standard Algebraic Notation)
        board.doMove("e4"); 
        
        // Make a move using Square constants
        board.doMove(new Move(Square.E7, Square.E5));

        // Print the board to console
        System.out.println(board.toString());
    }
}

```

**Output:**

```text
r n b q k b n r
p p p p . p p p
. . . . . . . .
. . . . p . . .
. . . . P . . .
. . . . . . . .
P P P P . P P P
R N B Q K B N R
Side: WHITE

```

---

## API Cheat Sheet

The `Board` class is the heart of the library. Here are the most essential commands for manipulating state. Each section below lists only the main methods of each API; see the Javadoc in the source for the complete list.

### Board

#### ♟️ Move Execution & History

| Action | Method | Description |
| --- | --- | --- |
| **Do Move (SAN)** | `board.doMove("Nf3")` | Parses and executes a SAN move string. |
| **Do Move (Object)** | `board.doMove(new Move(sq1, sq2))` | Executes a move object (faster). |
| **Undo Move** | `board.undoMove()` | Reverts the last move and returns it. |
| **Get Legal Moves** | `board.legalMoves()` | Returns a `List<Move>` of all valid moves. |
| **Check Legality** | `board.isMoveLegal(move, true)` | returns `boolean` if a specific move is valid. |

#### State Inspection

| Action | Method | Description |
| --- | --- | --- |
| **Current Side** | `board.getSideToMove()` | Returns `Side.WHITE` or `Side.BLACK`. |
| **Get Piece** | `board.getPiece(Square.E4)` | Returns the piece at a square (or `Piece.NONE`). |
| **Find Pieces** | `board.getPieceLocation(Piece.WHITE_KING)` | Returns `List<Square>` of that piece type. |
| **Game Over?** | `board.isMated()` | Returns `true` if the side to move is checkmated. |
| **Stalemate?** | `board.isStaleMate()` | Returns `true` if no moves are possible but not in check. |
| **In Check?** | `board.isKingAttacked()` | Returns `true` if the current King is under attack. |
| **Draw?** | `board.isDraw()` | Checks all draw rules (repetition, 50-move, insufficient material). |

#### Persistence (FEN)

| Action | Method | Description |
| --- | --- | --- |
| **Get FEN** | `board.getFen()` | Exports current state to FEN string. |
| **Load FEN** | `board.loadFromFen(fenString)` | Resets board to the specific FEN position. |

### Move

`Move` is an immutable value: origin square, destination square, and optional promotion piece.

| Action | Method | Description |
| --- | --- | --- |
| **Create from squares** | `new Move(Square.E2, Square.E4)` | Creates a move from origin to destination. |
| **Create promotion** | `new Move(Square.E7, Square.E8, Piece.WHITE_QUEEN)` | Creates a promotion move with the given piece. |
| **Parse coordinates** | `new Move("e7e8q", Side.WHITE)` | Parses UCI coordinates with optional promotion piece. |
| **Origin / destination** | `move.getFrom()`, `move.getTo()` | Returns the origin or destination `Square`. |
| **Promotion piece** | `move.getPromotion()` | Returns the promotion `Piece`, or `Piece.NONE`. |
| **Coordinate string** | `move.toString()` | Returns UCI text such as `e2e4` or `e7e8q`. |
| **Get SAN** | `move.getSan()` | Returns SAN previously set by a parser, or `null`. |
| **Set SAN** | `move.setSan("e4")` | Stores SAN text on the move. |
| **Compare** | `move.equals(other)` | Compares origin, destination, and promotion. |

### MoveList

`MoveList` extends `LinkedList<Move>` and converts between moves and SAN/FAN text. It starts from the standard position or a custom FEN.

| Action | Method | Description |
| --- | --- | --- |
| **Create** | `new MoveList()`, `new MoveList(fen)` | Empty list from standard start or custom FEN. |
| **Load SAN** | `list.loadFromSan("1. e4 e5 2. Nf3")` | Parses SAN text, ignoring move numbers and NAGs. |
| **Load coordinates** | `list.loadFromText("e2e4 e7e5 g1f3")` | Parses UCI coordinate moves. |
| **Add SAN move** | `list.addSanMove("e4")` | Appends one SAN move with validation. |
| **Export SAN** | `list.toSan()`, `list.toSanWithMoveNumbers()` | Returns SAN text with or without move numbers. |
| **Export SAN array** | `list.toSanArray()` | Returns one SAN string per move. |
| **Export FAN** | `list.toFan()`, `list.toFanWithMoveNumbers()`, `list.toFanArray()` | Same as SAN, using figurine symbols. |
| **Position FEN** | `list.getFen()`, `list.getFen(n)` | Returns FEN after all moves or after the first `n` moves. |

### MoveGenerator

`MoveGenerator` provides static move generation. The `Board` methods `legalMoves()`, `pseudoLegalMoves()`, and `pseudoLegalCaptures()` wrap the main generators.

| Action | Method | Description |
| --- | --- | --- |
| **Legal moves** | `MoveGenerator.generateLegalMoves(board)` | Returns all legal moves for the position. |
| **Pseudo-legal moves** | `MoveGenerator.generatePseudoLegalMoves(board)` | Returns moves valid by piece movement only. |
| **Pseudo-legal captures** | `MoveGenerator.generatePseudoLegalCaptures(board)` | Returns pseudo-legal captures only. |
| **Pawn moves / captures** | `generatePawnMoves(board, moves)`, `generatePawnCaptures(board, moves)` | Appends pawn moves or captures to a mutable list. |
| **Piece moves** | `generateKnightMoves`, `generateBishopMoves`, `generateRookMoves`, `generateQueenMoves`, `generateKingMoves` | Each takes `(board, moves)` and appends moves to the list. |
| **Castling** | `generateCastleMoves(board, moves)` | Appends legal castling moves. |
| **Target mask** | `generate...Moves(board, moves, mask)` | Overloads accept a `long` mask of allowed target squares. |

### Game

`Game` represents a PGN game: metadata, move text, variations, comments, and optional board navigation. `GameFactory` creates game model objects manually.

| Action | Method | Description |
| --- | --- | --- |
| **Load moves** | `game.loadMoveText()`, `game.loadMoveText(moveText)` | Parses PGN move text into moves, comments, NAGs, and variations. |
| **Move list** | `game.getHalfMoves()` | Returns the main line `MoveList`. |
| **Move text** | `game.getMoveText()`, `game.setMoveText(moveText)` | Gets or sets raw PGN move text. |
| **Metadata** | `getWhitePlayer()`, `getBlackPlayer()`, `getResult()`, `getDate()`, `getRound()`, `getEco()`, `getOpening()`, `getVariation()`, `getPlyCount()`, `getAnnotator()`, `getTermination()` | Game metadata getters; matching `set...` setters exist. |
| **Variations** | `game.getVariations()`, `game.getComments()`, `game.getNag()` | Parsed variations (`Map<Integer, List<MoveList>>`), comments, and NAGs. |
| **PGN export** | `game.toPgn(includeVariations, includeComments)` | Exports metadata and moves as PGN; both flags are currently ignored and variations/comments are always included. |
| **Board** | `game.getBoard()`, `game.setBoard(board)` | Board used by navigation; `null` by default. |
| **Navigation** | `game.gotoMove(moves, index)`, `gotoFirst()`, `gotoLast()`, `gotoNext()`, `gotoPrior()` | Updates `game.getBoard()` when a board is set; overloads accept a `MoveList`. |
| **Factory** | `GameFactory.newEvent(name)`, `newRound(event, number)`, `newGame(id, round)`, `newPlayer(type, name)` | Builds event, round, game, and player objects. |

```java
Game game = new Game("game-1", new Round(new Event()));
game.loadMoveText(new StringBuilder("1. e4 e5 2. Nf3 Nc6"));

game.setBoard(new Board());
game.gotoMove(game.getHalfMoves(), 2); // position after 2. Nf3
System.out.println(game.getBoard().getFen());
```

### PgnHolder

`PgnHolder` loads a whole PGN file or string into memory and exposes events, players, and games.

| Action | Method | Description |
| --- | --- | --- |
| **Load file** | `new PgnHolder("games.pgn")` then `pgn.loadPgn()` | Loads the PGN file into memory. |
| **Load from string** | `new PgnHolder()`, `pgn.loadPgn(rawPgn)` | Loads PGN from a raw string. |
| **Get games** | `pgn.getGames()` | Returns the loaded `List<Game>`. |
| **Events / players** | `pgn.getEvent()`, `pgn.getPlayer()` | Maps of parsed events and players. |
| **Count games** | `pgn.countGamesInPgnFile()` | Counts `[Event ...]` tags in the file without loading it. |
| **Progress** | `pgn.getListener().add(games -> ...)` | Registers a `PgnLoadListener`, called with the loaded game count. |
| **Save** | `pgn.savePgn()` | Writes games to the configured filename. |

```java
PgnHolder pgn = new PgnHolder("games.pgn");
pgn.getListener().add(count -> System.out.println("Loaded " + count + " games"));
pgn.loadPgn();

Game game = pgn.getGames().get(0);
game.loadMoveText();
MoveList moves = game.getHalfMoves();
```

### PgnIterator & GameLoader

`PgnIterator` streams games one at a time without loading the whole file into memory.

| Action | Method | Description |
| --- | --- | --- |
| **Open file** | `new PgnIterator("games.pgn")` | Streams games using `LargeFile`. |
| **Custom source** | `new PgnIterator(largeFile)`, `new PgnIterator(lines)` | Reads from `LargeFile`, `Iterable<String>`, or `Iterator<String>`. |
| **Iterate** | `for (Game game : iterator)` | `PgnIterator` implements `Iterable<Game>`. |
| **Close** | `iterator.close()` | Releases file resources (`AutoCloseable`). |
| **Load one game** | `GameLoader.loadNextGame(lines)` | Reads the next game from a line iterator; returns `null` at end. |

### GameContext

`GameContext` holds variant rules and castling configuration. Standard chess is configured by default.

| Action | Method | Description |
| --- | --- | --- |
| **Create** | `new GameContext()`, `new GameContext(GameMode, VariationType)` | Creates a standard context or one for the given mode and variation. |
| **Access from board** | `board.getContext()` | Returns the board's active `GameContext`. |
| **Configure Chess960** | `context.loadChess960(whiteKing, whiteRookOO, whiteRookOOO, blackKing, blackRookOO, blackRookOOO)` | Sets king and rook starting squares; pass `null` for a missing rook. |
| **Castle moves** | `context.getoo(side)`, `context.getooo(side)`, `context.getRookoo(side)`, `context.getRookooo(side)` | Returns king-side or queen-side king and rook castle moves. |
| **Castle checks** | `context.isCastleMove(move)`, `context.isKingSideCastle(move)`, `context.isQueenSideCastle(move)`, `context.hasCastleRight(move, right)` | Identifies castle moves and checks rights. |
| **Variant info** | `context.getVariationType()`, `context.getStartFEN()` | Returns current variation and starting FEN. |

---

## ⚡ Power Features

### 1. PGN Parsing (Large Databases)

Chesslib includes a streaming `PgnIterator` that allows you to parse multi-gigabyte PGN files without memory exhaustion.

```java
// Iterate through a PGN file game by game
PgnIterator games = new PgnIterator("grandmaster_games.pgn");

for (Game game : games) {
    System.out.println("Event: " + game.getRound().getEvent().getName());
    System.out.println("White: " + game.getWhitePlayer().getName());
    System.out.println("Black: " + game.getBlackPlayer().getName());
    
    // Load the moves to replay them
    game.loadMoveText();
    MoveList moves = game.getHalfMoves();
}

```

### 2. MoveList & SAN Handling

Easily convert between standard chess notation and internal move objects.

```java
// Load a game sequence from a string
MoveList list = new MoveList();
list.loadFromSan("1. e4 e5 2. Nf3 Nc6 3. Bb5 a6");

// Export to SAN array
String[] sanMoves = list.toSanArray();

// Apply all moves to a board
Board board = new Board();
for (Move move : list) {
    board.doMove(move);
}

```

### 3. Bitboards (For Engine Devs)

Access the raw 64-bit integer (long) representations of the board for high-performance bitwise operations.

```java
// Get a bitmask of all White Pawns
long whitePawns = board.getBitboard(Piece.WHITE_PAWN);

// Get a bitmask of all occupied squares
long allPieces = board.getBitboard();

// Example: Check if A1 is occupied using bitwise AND
boolean isOccupied = (allPieces & (1L << Square.A1.ordinal())) != 0;

```

### 4. Event Listeners

Hooks are available for UI updates or logging when the board state changes. Event types are `ON_MOVE`, `ON_UNDO_MOVE`, and `ON_LOAD`.

```java
board.addEventListener(BoardEventType.ON_MOVE, event -> {
    Move move = (Move) event;
    System.out.println("Move played: " + move);
    // Trigger GUI update here...
});

// Remove a listener with board.removeEventListener(type, listener)
```

### 5. Board Comparison & Hashing

* **`board.getZobristKey()`**: Returns the Zobrist hash (long) for rapid transposition table lookups.
* **`board.getPolyglotKey()`**: Returns the Polyglot-compatible hash key for opening books.
* **`board.getPositionId()`**: Returns a FEN-based position identifier without move counters.
* **`board.strictEquals(otherBoard)`**: Compares position **AND** move history (crucial for 3-fold repetition detection).

---

## Performance & Testing

### Perft (Performance Test)

Validate the move generator against known node counts. This is standard practice when developing engines to ensure bug-free move generation.

```java
static long perft(Board board, int depth) {
    if (depth == 0) {
        return 1;
    }
    long nodes = 0;
    for (Move move : board.legalMoves()) {
        board.doMove(move, true);
        nodes += perft(board, depth - 1);
        board.undoMove();
    }
    return nodes;
}

// Calculate nodes at depth 5 (Standard Start Position)
// Should return 4,865,609
long nodes = perft(new Board(), 5);
```

Reference node counts are also checked by `PerftTest` with `mvn test -Dtest=PerftTest`.

---

## Contributing

We welcome pull requests! Please ensure all tests pass before submitting.

* **Bug Reports:** Please provide a minimal reproduction case (FEN + Move).
* **Feature Requests:** Open an issue to discuss.

## ♛ Chess960 (Fischer Random) Support

Full Chess960 castling support is included. All 960 starting positions are handled correctly, including move generation, validation, execution, undo, SAN parsing, and FEN round-trip.

### Detection

Chess960 is detected automatically when loading a FEN with Shredder-FEN castling notation or non-standard king position. You can also force it explicitly:

```java
board.loadFromFen("bnqbrnkr/pppppppp/8/8/8/8/PPPPPPPP/BNQBRNKR w KQkq - 0 1", true);
```

### Castling

King always ends on g-file (O-O) or c-file (O-O-O). Rook always ends on f-file (O-O) or d-file (O-O-O). Edge cases handled: king already on destination, king/rook adjacent, rook between king start/dest.

### UCI Notation

Use `board.toUci(move)` and `board.fromUci(uciString)` for Chess960 UCI convention (king-to-rook encoding):

```java
Board board = new Board();
board.loadFromFen("bnqbrnkr/pppppppp/8/8/8/8/PPPPPPPP/BNQBRNKR w KQkq - 0 1");
Move oo = board.getContext().getoo(Side.WHITE);
board.toUci(oo);    // "g1h1" (king→rook)
Move parsed = board.fromUci("g1h1");  // returns the O-O castle move
```

In standard chess, `toUci()` and `fromUci()` behave identically to `move.toString()` and `new Move(uci, side)`.

## License

This project is licensed under the Apache 2.0 License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

> **Showcase:** Check out [kengine](https://github.com/bhlangonijr/kengine), a reference chess engine implementation using Chesslib.

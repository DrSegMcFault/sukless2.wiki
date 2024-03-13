# Util.hxx
* This file contains the declarations and definitions of chess types, general c++ helper functions, fen, and bit utilities

## Core structures and enumerations
### Bitboard
```C++
  using Bitboard = uint64_t;
```
### Board
* the collection of all bit boards
* 16 items:
* there are 12 pieces: 6 white, 6 black 
* there are 3 occupancy boards: WhiteAll, BlackAll, All
* plus one empty item
* commonly indexed by the Piece enum

```C++
  using Board = std::array<Bitboard, 16>;
```

### Color
* this enum is what defines the sides for chess. it is not an enum class so that it can be implictly converted to
int, and thus can be used as an index into a subscript-able container

```C++
    enum Color {
        White,
        Black
    };
```

### MoveResult
* this enum defines the result of a chess move

```C++
  enum class MoveResult {
    Illegal,     // move was illegal and not performed
    Valid,       // move was legal and performed
    Check,       // move was legal and performed and now the current side to move is in check
    Checkmate,   // move was legal and performed and now the current side to move is in checkmate, the game is over
    Stalemate,   // move was legal and performed and the result was Stalemate, the game is over
    Draw         // move was legal and performed and the result was a draw of the game, the game is over
  };
```

### Piece
* This enum defines the pieces on the chess board.
* It is commonly used to index into arrays, so it is explicitly not an enum class
* The WhiteAll, BlackAll, and All values are values specifically for indexing into the list of Bitboards inside the BoardManager class.
* If you want to iterate over the Pieces, use the iterators defined later in this file, they are WhitePieces, BlackPieces, and AllPieces
  
```C++
  enum Piece {
    NoPiece,
    WhitePawn, WhiteKnight, WhiteBishop,
    WhiteRook, WhiteQueen,  WhiteKing,
    BlackPawn, BlackKnight, BlackBishop,
    BlackRook, BlackQueen,  BlackKing,
    WhiteAll,  BlackAll,    All
  };
```
### Move
* This struct defines what a chess Move is in a simple way for the purposes of being used by a front end

```C++
 struct Move {
    uint8_t from;      // the square (0-63) that the piece is currently located on
    uint8_t to;        // the square (0-63) that the piece wants to move to
    Piece promoted_to; // if applicable, the selected promotion piece
  };
```
### HashedMove
* This union is the 'internal' move representation. It contains much more information than the above structure.
* explode() decodes the individual elements into a tuple for easy use
* toMove() converts this into the simple Move struct mentioned previously

```C++
 union HashedMove {
    struct {
      uint32_t source : 6;
      uint32_t target : 6;
      uint32_t piece : 5;
      uint32_t promoted : 5;
      uint32_t capture : 1;
      uint32_t double_push : 1;
      uint32_t enpassant : 1;
      uint32_t castling : 1;
      uint32_t : 6;
    } m;

    uint32_t hashed;

    bool operator==(const HashedMove& other) const {
      return hashed == other.hashed;
    }

    auto explode() const {
      return
          std::make_tuple(static_cast<uint8_t>(m.source), static_cast<uint8_t>(m.target),
                          static_cast<Piece>(m.piece), static_cast<Piece>(m.promoted),
                          static_cast<bool>(m.capture), static_cast<bool>(m.double_push),
                          static_cast<bool>(m.enpassant), static_cast<bool>(m.castling));
    }

    chess::Move toMove() const {
      return { static_cast<uint8_t>(m.source),
               static_cast<uint8_t>(m.target),
               static_cast<chess::Piece>(m.promoted) };
    }
  };
```

### CastlingRights
* This enum defines all the castling rights for both white and black
* The reason the values are strange and that it derives from uint8_t is that
* this enum is used to encode all castling rights into 4 bits

```C++
  enum class CastlingRights : uint8_t {
    WhiteKingSide = 1,       // Binary: 0001
    WhiteQueenSide = 2,      // Binary: 0010
    WhiteCastlingRights = 3, // Binary: 0011
    BlackKingSide = 4,       // Binary: 0100
    BlackQueenSide = 8,      // Binary: 1000
    BlackCastlingRights = 12 // Binary: 1100
  };
```
### State
* This struct is the container for all chess related state information about a board

```C++
  struct State {
    uint8_t castling_rights = 15; // uint8_t equivalent of the CastlingRights enum
    uint8_t half_move_clock = 0;
    uint8_t full_move_count = 1;
    uint8_t en_passant_target = chess::NoSquare;
    Color side_to_move = White;
  };
```



# Chapter 1 Data Model

## Sea of Nodes IR (Object Graph)
This graph illustrates the objects and edges created when parsing a statement like `return 42;`.

```mermaid
graph TD
    A[StartNode]
    B[ConstantNode]
    C[ReturnNode]

    B --> A
    C --> A
    C --> B
```

## Class Diagram
This class diagram shows the structure of the classes in Chapter 1.

```mermaid
classDiagram
    class Node {
        int nid
        list inputs
        list outputs
        Node in()
        int nIns()
        int nOuts()
        bool isCFG()
    }

    class StartNode {
        bool isCFG()
    }

    class ConstantNode {
        long value
    }

    class ReturnNode {
        Node ctrl()
        Node expr()
        bool isCFG()
    }

    Node <|-- StartNode
    Node <|-- ConstantNode
    Node <|-- ReturnNode

    class Lexer {
        string input
        int position
        bool match()
        long parseNumber()
        bool isEof()
    }

    class Parser {
        Lexer lexer
        StartNode START
        ReturnNode parse()
        Node parseStatement()
        Node parseReturn()
        Node parseExpression()
        Node parsePrimary()
        Node parseIntegerLiteral()
    }

    Parser --> Lexer
    Parser --> StartNode
```

## Interaction Diagram (Sequence Diagram)
This sequence diagram shows the interaction between the Parser, Lexer, and Node creation when parsing `return 42;`.

```mermaid
sequenceDiagram
    participant Main
    participant Parser
    participant Lexer
    participant Nodes

    Main->>Parser: create
    Parser->>Lexer: create
    Parser->>Nodes: create StartNode

    Main->>Parser: parse
    Parser->>Lexer: check syntax
    Parser->>Nodes: create ConstantNode
    Parser->>Nodes: create ReturnNode
    Parser-->>Main: ReturnNode
```
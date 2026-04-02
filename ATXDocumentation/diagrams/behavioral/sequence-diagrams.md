# Behavioral Diagrams

## Sequence Diagram — Contact CRUD Operations

### Add New Contact

```mermaid
sequenceDiagram
    participant U as User
    participant F as frmAgenda
    participant D as Data1 Control
    participant DB as Agenda.mdb
    
    U->>F: Click "Novo" (cmdAdd)
    F->>F: Calculate next Código
    F->>F: Validate fields (0-8)
    alt Any field empty
        F->>U: MsgBox "Preencha o campo..."
    else All fields valid
        F->>D: Data1.Recordset.AddNew
        D->>DB: INSERT record
        F->>F: Set Código field
        F->>F: Disable delete button
    end
```

### Delete Contact

```mermaid
sequenceDiagram
    participant U as User
    participant F as frmAgenda
    participant D as Data1 Control
    participant DB as Agenda.mdb
    
    U->>F: Click "Excluir" (cmdDelete)
    F->>F: Check RecordCount > 1
    alt Last record
        F->>U: MsgBox "Cannot delete last record"
    else Multiple records
        F->>U: MsgBox "Confirm delete?"
        alt User confirms
            F->>D: Data1.Recordset.Delete
            D->>DB: DELETE record
            F->>D: Data1.Refresh
            F->>D: Data1.Recordset.MoveLast
        else User cancels
            Note over F: No action
        end
    end
```

### Update Contact

```mermaid
sequenceDiagram
    participant U as User
    participant F as frmAgenda
    participant D as Data1 Control
    participant DB as Agenda.mdb
    
    U->>F: Edit fields + Click "Salvar" (cmdUpdate)
    F->>D: Data1.UpdateRecord
    D->>DB: UPDATE record
    F->>D: Bookmark = LastModified
    F->>F: LoadPicture(photo path)
    F->>F: VisualizarImpressão()
```

## Activity Diagram — Search Workflow

```
┌─────────────────────┐
│  User enters search  │
│  text and selects    │
│  field from combo    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Build criteria:     │
│  [Field]='[Text]'    │
└──────────┬──────────┘
           │
           ▼
     ┌─────────────┐
     │ cont = 0 ?  │
     └──┬──────┬───┘
        │Yes   │No
        ▼      ▼
┌──────────┐ ┌──────────────┐
│ FindFirst│ │  FindNext     │
└────┬─────┘ └──┬───────────┘
     │          │
     ▼          ▼
     ┌──────────────────┐
     │ NoMatch = True?  │
     └──┬──────────┬────┘
        │Yes       │No
        ▼          ▼
┌──────────┐  ┌──────────────┐
│cont = 0  │  │ cont = cont+1│
│(reset)   │  │ (show match) │
└──────────┘  └──────────────┘
        │          │
        └────┬─────┘
             ▼
     ┌──────────────┐
     │ Clear search │
     │ text field   │
     └──────────────┘
```

## State Diagram — Winsock Socket States (frmChatCliente)

```mermaid
stateDiagram-v2
    [*] --> Closed: Initial State
    Closed --> Open: Socket.Close then Connect
    Open --> Resolving: DNS Resolution
    Resolving --> Resolved: Host Found
    Resolved --> Connecting: TCP Handshake
    Connecting --> Connected: State = 7
    Connecting --> Error: State = 9
    Connected --> Closed: Socket.Close / Disconnect
    Connected --> PeerClosing: Remote closes
    PeerClosing --> Closed: Connection terminated
    Error --> Closed: Socket.Close
```

**State Values (from VB6 Winsock):**
```
0 = Closed         (sckClosed)
1 = Open           (sckOpen)
2 = Listening       (sckListening)
3 = Connection Pending (sckConnectionPending)
4 = Resolving Host  (sckResolvingHost)
5 = Host Resolved   (sckHostResolved)
6 = Connecting      (sckConnecting)
7 = Connected       (sckConnected)
8 = Peer Closing    (sckClosing)
9 = Error           (sckError)
```

**Connection Flow in cmdConectar_Click:**
```
Start → Close socket → Connect(IP, 23) → Poll Loop:
  ┌──── DoEvents ────┐
  │ If State = 7 → ──┤──► "Conectado a [IP]"
  │ If State = 9 → ──┤──► "Erro na conexao a [IP]" → Close
  └──────────────────┘
```

## Sequence Diagram — Chat Message Flow

```mermaid
sequenceDiagram
    participant Client as frmChatCliente
    participant Net as Winsock (Port 23)
    participant Server as Remote Server
    
    Client->>Client: Validate connected
    Client->>Client: Validate nickname
    Client->>Client: Validate message
    Client->>Net: SendData "[CRLF]========[Nick] - IP: [IP][CRLF][Message]"
    Net->>Server: TCP Data
    Server->>Net: Response/Broadcast
    Net->>Client: socket_DataArrival
    Client->>Client: Append to txtPapo
```

## Cross-References

- [Structural Diagrams](../diagrams/structural/component-diagrams.md)
- [Architecture Diagrams](../diagrams/architecture/system-context.md)
- [Workflows](../behavior/workflows.md)
- [Business Logic](../behavior/business-logic.md)

# seance
Seance is a Kiro-powered AI agent platform that resurrects dead, legacy, and incompatible technologies through natural language. It stitches together Frankenstein's monster-like workflows that breathe new life into technical debt by orchestrating communications between modern LLMs and obsolete systems (SOAP APIs, abandoned databases)
/seance
  /.kiro                    # REQUIRED: Kiro configuration
    /specs/                 # API specifications for dead systems
      soap-legacy.json      # WSDL-transformed spec
      abandoned-rest-api.json # Deprecated 2012 API
      ancient-database.json # Legacy schema definitions
    
    /hooks/                 # Agent possession logic
      necromancer.ts        # Main orchestration hook
      phantom-bridge.ts     # Protocol translation hook
      safety-guard.ts       # Prevents unsafe operations
    
    /steering/              # Agent behavior guides
      seance-protocol.md    # Rules for channeling dead APIs
      safety-guardrails.md  # Prevent "poltergeist" errors
      ectoplasm-handler.md  # Error recovery for failed possessions
    
    /mcp/                   # Model Context Protocol
      tools-config.json     # Available necromancy tools
      legacy-possessions/   # Dynamic tool definitions
  
  /apps
    /seance-ui              # Spooky frontend
    /phantom-bridge         # Protocol translation service
  
  /legacy-simulators        # Demo dead systems
    /soap-server            # Simulated mainframe
    /ancient-database       # 1990s schema
    /abandoned-crm          # Discontinued API
  
  README.md
  LICENSE (MIT)

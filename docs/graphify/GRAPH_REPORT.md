# Graph Report - SmartWard-Linux  (2026-12-28)

## Corpus Check
- Large corpus: 372 files · ~830,856 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 5914 nodes · 16361 edges · 263 communities (249 shown, 14 thin omitted)
- Extraction: 87% EXTRACTED · 13% INFERRED · 0% AMBIGUOUS · INFERRED: 2150 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Project
- JSONValue
- .save()
- cytoscape.min.js
- RetrievedPassage
- Article
- ModelContext
- String
- VoiceConfirmationGate
- KnowledgeStore
- OllamaClient
- .makeContainer()
- DailyBudget
- GraphIndexer
- LLMResponse
- Retriever
- ArticleSummary
- VoiceCommand
- Plugin.swift
- Set
- VoiceContext
- Sendable
- Foundation
- BYOKLLMKit
- StrategistRunner
- ArticleReadoutController
- LLMCompletionError
- LibraryFixture
- BiometricEvaluation
- Identifiable
- LLMRequest
- ReadoutPlayback
- LLMProvider
- AnalyzerCommandRecognizer
- VoiceCommandController
- GitHubClient
- AppLockCoordinator
- .parse()
- BiometricService
- FileCache
- AppSettings
- XCTest
- LLMService
- ReadAloudProfiles
- .dismiss()
- ThemeNode
- .run()
- SmartWardEngine
- BackupView
- LLMChatMessage
- GitHubDeviceFlow
- CatalogEntry
- FallbackLLM
- HTTPTransport
- GraphView
- .aggregate()
- ShimObjectState
- VectorIndex
- View
- BriefError
- server.py
- StrategyItemKind
- PersistentModel
- RawItem
- SharedInbox
- LocalLLMEngine
- LocalizedError
- say()
- SQLiteDatabase
- SourceKind
- GraphSnapshot
- .extract()
- SpeechCommandRecognizer
- RetrievalKit
- XCTestCase
- LLMStreamEvent
- ConversationView
- VoiceConversationController
- PolitenessGate
- WireModels.swift
- CappedFetch
- IngestError
- OnboardingProposal
- VoiceCommandTests
- Phase 5: Hardening
- .refresh()
- Pipeline module (ingestion, graph, searc
- Library
- OpenAITTSEngine
- AVFoundation
- Invariant D5: Private content never goes
- PINService
- PINAttemptResult
- ElevenLabsTTSEngine
- SourceFetcher
- .body()
- .outcome()
- CodingKeys
- LoopbackHTTPServer
- GraphRAG
- .analyze()
- Dependency
- InterestModel
- CodingKeys
- .energies()
- VoiceTranscriptTests
- DigestCluster
- HybridSearchIndex
- Parent
- AskStrategistIntent
- Ingestion pipeline: fetch, clean, triage
- BYOKLLMKit
- PriceBook
- .fetch()
- ModelCatalogController
- PackageDescription
- .hasKey()
- .fetchURL()
- .load()
- .check()
- HTTPResponse
- ProjectArticlesTests
- PipelineController
- SmartWardKit.KnowledgeStore (SwiftData m
- PerfTrace
- Article (SwiftData model)
- ThemeNode (SwiftData model)
- StreamDelegate
- Coordinator
- ContextAssembler
- LexicalIndex
- GitHubAccount
- ConversationMode
- ReadoutSegment
- Approval Before Actions
- Strategist Layer
- .segments()
- SpeechService
- SearchHit
- .check()
- Chunker
- .check()
- RootView
- BackgroundWork
- SmartWard (iOS Application Target)
- VoiceLoopConfig
- .seededEngine()
- .makeFixture()
- IndexingDetailsView
- VoiceSettings
- SmartWardShare (Share Extension Target)
- Prompt-injection defense
- ShareModel
- .check()
- OpenAITTSEngineTests
- AppLockPolicy
- ModelContainer
- Anchor
- ModelFallback
- AppLockController
- ArticleReaderView
- SmartWard XcodeGen Project Spec
- NSObject
- Handler
- PINFileSecretStore
- .score()
- .check()
- RefreshEagerness
- EchoHandler
- Accessibility Verification Pass
- GraphRAG Latency Budget (NFR-4: p95 unde
- ShimKey
- KeychainLockoutStore
- PINLockoutTests
- .installRemoteControls()
- Refusal
- .text()
- StepProgress
- SeededRandom
- Scenario
- DeveloperView
- VoiceSpeaker
- .start()
- ProjectEntity
- What the Simulator Can't Show
- Inference Layer
- ContextAssembler token budget and fencin
- BYOKFileSecretStore
- .parseSSELine()
- TTSError
- GitHubError
- .score()
- .decode()
- .check()
- .canonicalize()
- BiometryType
- .service()
- FakeCompleter
- TopK
- .fromPastedURL()
- TopK
- CodingKeys
- .check()
- GitHubProjectSection
- StrategistCore (tool loop, prompts, brie
- Packages/SmartWardKit (local SPM package
- SmartWardKit (Local Swift Package)
- NLEmbeddingProvider
- FakeEmbeddingProvider
- ShareSheet
- .items()
- RobotsRules
- ModelConfiguration
- GraphRunStats
- .documents()
- LexicalIndex
- FakeEmbedder
- SourceKindOption
- .withLock()
- ElevenLabsTTSEngineTests
- ParsedFeed
- GitHubRepo
- .allowsRedirect()
- ArchiveError
- FetchDescriptor
- Why
- Strength
- Graph View
- AppTab
- Failure
- BiometricLockKit
- UntrustedText (body/attribute inside its
- KeychainDomainStateStore
- .audioPlayerDidFinishPlaying()
- Provenance
- .speakableText()
- ExtractedGraph
- .graphML()
- .update()
- DigestController
- Living Project Brief
- RepoSync.swift
- Edge
- GraphViewKitResources
- TTSError
- .isLoopback()
- Chunk (SwiftData model)
- DecisionProviding protocol seam
- LLMProviderTests
- Phase
- Status
- ArticleSummaryError
- VoiceSpeedChange
- .send()
- Apple Intelligence Preflight
- Phase
- VoiceReadingFilter
- Scope
- Answer
- .index()
- Refused
- graphify_refresh.sh
- shim.h

## God Nodes (most connected - your core abstractions)
1. `ModelContext` - 154 edges
2. `Article` - 121 edges
3. `KnowledgeStore` - 118 edges
4. `SwiftData` - 102 edges
5. `XCTest` - 97 edges
6. `JSONValue` - 95 edges
7. `LLMProvider` - 82 edges
8. `Project` - 80 edges
9. `VoiceCommand` - 79 edges
10. `LLMRequest` - 70 edges

## Surprising Connections (you probably didn't know these)
- `.missingKeyWarning` --calls--> `LLMProvider`  [INFERRED]
  SmartWard/Chat/ConversationView.swift → Packages/OnDeviceKit/Packages/BYOKLLMKit/Sources/BYOKLLMKit/LLMProvider.swift
- `.canStart` --references--> `LLMProvider`  [INFERRED]
  SmartWard/Chat/NewConversationView.swift → Packages/OnDeviceKit/Packages/BYOKLLMKit/Sources/BYOKLLMKit/LLMProvider.swift
- `.matches` --references--> `ThemeNode`  [INFERRED]
  SmartWard/Graph/GraphView.swift → Packages/SmartWardKit/Sources/KnowledgeStore/Models.swift
- `.parameterSummary` --calls--> `Summary`  [INFERRED]
  SmartWard/Intents/SmartWardIntents.swift → Packages/SmartWardKit/Sources/Pipeline/PerfTrace.swift
- `SourceIntake (shared validation for adding sources)` --implements--> `add_source Tool`  [INFERRED]
  CLAUDE.md → README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Build Targets and the Package Products They Link** — project_smartward, project_smartwardshare, project_smartwardkit, project_ondevicekit, project_shareinbox, project_knowledgestore, project_strategistcore, project_ingestkit, project_applock, project_pipeline, project_byokllmkit, project_modelcatalogkit, project_pinlockkit, project_biometriclockkit [EXTRACTED 1.00]
- **Device-Only Capabilities the Simulator Cannot Verify** — docs_device_testing_apple_intelligence_on_device_triage, docs_device_testing_on_device_theme_extraction, docs_device_testing_summarized_on_device_digest, docs_device_testing_background_processing_bgtaskscheduler, docs_device_testing_share_extension_safari_capture, docs_device_testing_app_lock_face_id, docs_device_testing_siri_ask_smartward, docs_device_testing_shortcuts_app_intents [EXTRACTED 1.00]
- **Ingestion pipeline and politeness subsystem** — claude_ingestkit, claude_politenessgate, claude_articleextractor, claude_reposync, claude_pipelinerunner, claude_articleindexer, claude_embeddingmodel, claude_politeness_invariant, claude_idempotent_stages [EXTRACTED 1.00]
- **Phase 1 Foundation feature set** — readme_phase1_foundation, readme_knowledgestore, readme_app_shell, readme_strategist_chat, readme_onboarding_interview, readme_github_signin, readme_repo_sync, readme_app_lock [EXTRACTED 1.00]
- **Inference tier stack T0-T3** — docs_plan_inference_tiers, docs_plan_t0_heuristics, docs_plan_t1_foundation_models, docs_plan_t2_cheap_byok, docs_plan_t3_frontier_byok, docs_plan_applefmkit, docs_plan_byokllmkit, docs_plan_modelcatalogkit, docs_plan_usageledger [EXTRACTED 1.00]
- **Knowledge Layer subsystem** — docs_plan_knowledge_layer, docs_plan_retrievalkit, docs_plan_graphkit, docs_plan_graphretrievalkit, docs_plan_entityresolver, docs_plan_contextassembler, docs_plan_graphrag [EXTRACTED 1.00]
- **SwiftData theme-graph entity set** — docs_plan_themenode, docs_plan_entityalias, docs_plan_mention, docs_plan_themeedge, docs_plan_chunk, docs_plan_article, docs_plan_message, docs_plan_conversation, docs_plan_project, docs_plan_projectlink, docs_plan_projectbrief, docs_plan_strategyitem, docs_plan_interestprofile, docs_plan_readingsignal, docs_plan_source, docs_plan_usagerecord [EXTRACTED 1.00]
- **App Group Shared-Container Mechanism (extension writes, app imports)** — project_app_group_entitlement, project_shareinbox, project_smartward, project_smartwardshare, docs_device_testing_app_group_registration [INFERRED 0.85]
- **Prompt isolation and approval boundary** — readme_approval_before_actions, readme_reference_fencing, readme_prompt_fence_escaping, readme_red_team_suite, readme_poisoned_corpus, readme_private_content_policy, claude_untrustedtext, claude_contextpolicy, claude_action_confirmation, claude_untrusted_text_rule [INFERRED 0.85]

## Communities (263 total, 14 thin omitted)

### Community 0 - "Project"
Cohesion: 0.05
Nodes (52): ContextPolicy, Bool, Chunk, BriefRevision, Chunk, Conversation, EntityAlias, InterestProfile (+44 more)

### Community 1 - "JSONValue"
Cohesion: 0.03
Nodes (54): ExpressibleByArrayLiteral, ExpressibleByBooleanLiteral, ExpressibleByDictionaryLiteral, ExpressibleByFloatLiteral, ExpressibleByIntegerLiteral, ExpressibleByNilLiteral, ExpressibleByStringLiteral, error (+46 more)

### Community 2 - ".save()"
Cohesion: 0.06
Nodes (39): .stage, ArticleStage, cleaned, embedded, extracted, failed, fetched, linked (+31 more)

### Community 3 - "cytoscape.min.js"
Cohesion: 0.05
Nodes (58): a(), Ao(), b(), Ba(), cs(), d(), dc(), ds() (+50 more)

### Community 4 - "RetrievedPassage"
Cohesion: 0.05
Nodes (42): Decodable, ExtractedArticle, Date, Arguments, FetchURLTool, .asksForApproval, .definition, URL (+34 more)

### Community 5 - "Article"
Cohesion: 0.04
Nodes (53): NavigationPath, Article, Chunk, Candidate, Match, .id, ProjectArticles, Date (+45 more)

### Community 6 - "ModelContext"
Cohesion: 0.05
Nodes (33): Encodable, RepoSync, Date, Int, Source, SharedImport, Date, Source (+25 more)

### Community 7 - "String"
Cohesion: 0.06
Nodes (31): CatalogFetcher, JSONDecoder, Int, ArticleSummaryOutput, BYOKArticleSummarizer, ExtractionOutput, String, .sentenceList (+23 more)

### Community 8 - "VoiceConfirmationGate"
Cohesion: 0.05
Nodes (29): DigestReadout, .names, Entry, Fingerprint, Date, Double, Int, TimeInterval (+21 more)

### Community 9 - "KnowledgeStore"
Cohesion: 0.06
Nodes (12): BackgroundTasks, IngestKit, KnowledgeStore, Observation, ShareInbox, GitHubConfig, Triage.Strength, .label (+4 more)

### Community 10 - "OllamaClient"
Cohesion: 0.06
Nodes (37): ExtractionBusy, .errorDescription, LocalArticleSummarizer, LocalBackends, LocalDigestSummarizer, LocalEntityExtractor, LocalModelConfig, LocalRelevanceJudge (+29 more)

### Community 11 - ".makeContainer()"
Cohesion: 0.09
Nodes (19): Bool, URL, FetchedPageImport, Bool, Date, Source, URL, ArticleSummaryTests (+11 more)

### Community 12 - "DailyBudget"
Cohesion: 0.07
Nodes (26): DailyBudget, Calendar, Date, UsageLedger, ArticleSummarizer, ArticleSummarizing, Bool, Date (+18 more)

### Community 13 - "GraphIndexer"
Cohesion: 0.07
Nodes (31): Error, EntityExtracting, ExtractionTier, byok, onDevice, ExtractionAttempt, ExtractionJob, ExtractionResult (+23 more)

### Community 14 - "LLMResponse"
Cohesion: 0.06
Nodes (32): AnthropicStreamAccumulator, AnthropicWire, Block, text, toolUse, Data, Int, LLMContentBlock (+24 more)

### Community 15 - "Retriever"
Cohesion: 0.09
Nodes (24): Document, EmbeddingProviding, Float, HybridRetriever, .underlyingRetriever, Bool, Chunk, Document (+16 more)

### Community 16 - "ArticleSummary"
Cohesion: 0.06
Nodes (29): NSRegularExpression, ArticleSummaryPrompt, .schema, ArticleSummary, .isEmpty, Question, about, evidence (+21 more)

### Community 17 - "VoiceCommand"
Cohesion: 0.04
Nodes (52): VoiceCommand, aboutTheme, acceptBriefUpdate, ask, back, clearSearch, .confirmation, decline (+44 more)

### Community 18 - "Plugin.swift"
Cohesion: 0.08
Nodes (42): AccessorDeclSyntax, AccessorMacro, AttributeSyntax, CompilerPlugin, DeclGroupSyntax, DeclSyntax, DeclSyntaxProtocol, ExtensionDeclSyntax (+34 more)

### Community 19 - "Set"
Cohesion: 0.12
Nodes (16): SessionGraph, EntityChunkIndex, Chunk, GraphExpander, Float, Int, GraphRetriever, Int (+8 more)

### Community 20 - "VoiceContext"
Cohesion: 0.08
Nodes (21): VoiceContext, Action, Answer, action, Outcome, actions, notUnderstood, Bool (+13 more)

### Community 21 - "Sendable"
Cohesion: 0.16
Nodes (40): Codable, Equatable, GitHubUser, ApplyResult, Result, Int, AliasRecord, ArticleRecord (+32 more)

### Community 22 - "Foundation"
Cohesion: 0.07
Nodes (13): Accelerate, ArgumentParser, ExpressibleByArgument, Foundation, FoundationNetworking, FoundationXML, NaturalLanguage, CosineSimilarity (+5 more)

### Community 23 - "BYOKLLMKit"
Cohesion: 0.06
Nodes (6): AppIntents, BYOKLLMKit, FoundationModels, ModelCatalogKit, StrategistCore, UserNotifications

### Community 24 - "StrategistRunner"
Cohesion: 0.10
Nodes (26): confirm, StrategistEvent, awaitingConfirmation, confirmationResolved, roundFinished, textDelta, toolCall, toolResult (+18 more)

### Community 25 - "ArticleReadoutController"
Cohesion: 0.09
Nodes (25): AVSpeechSynthesizerDelegate, MPRemoteCommand, ReadoutScope, summaryOnly, whole, ArticleReadoutController, .currentAnchor, .currentText (+17 more)

### Community 26 - "LLMCompletionError"
Cohesion: 0.07
Nodes (26): LLMCompleting, LLMCompletionError, .errorDescription, http, invalidStructuredOutput, .isRetryable, malformedResponse, missingResponseFormat (+18 more)

### Community 27 - "LibraryFixture"
Cohesion: 0.08
Nodes (24): BackupError, .errorDescription, newerVersion, notABackup, passphraseTooShort, unsupportedCompression, wrongPassphraseOrDamaged, EncryptedBackup (+16 more)

### Community 28 - "BiometricEvaluation"
Cohesion: 0.06
Nodes (31): LAPolicy, LocalAuthentication, Result, Void, BiometricEvaluation, canceled, failed, fallback (+23 more)

### Community 29 - "Identifiable"
Cohesion: 0.05
Nodes (42): CaseIterable, Identifiable, .status, BriefRevisionStatus, accepted, pending, rejected, superseded (+34 more)

### Community 30 - "LLMRequest"
Cohesion: 0.08
Nodes (18): Bool, LLMRequest, LLMToolChoice, auto, none, required, tool, groq (+10 more)

### Community 31 - "ReadoutPlayback"
Cohesion: 0.12
Nodes (12): ReadoutPlayback, .currentGroup, .isActive, .position, Bool, ReadoutPlaybackTests, BriefingTests, Fixture (+4 more)

### Community 32 - "LLMProvider"
Cohesion: 0.09
Nodes (29): LLMProvider, anthropic, .baseURL, deepseek, .displayName, .exampleModelID, .id, .isOpenAICompatible (+21 more)

### Community 33 - "AnalyzerCommandRecognizer"
Cohesion: 0.11
Nodes (18): AnalyzerInput, AsyncStream, AVAudioConverter, AVAudioFormat, AnalyzerCommandRecognizer, AnalyzerFeed, Session, AVAudioNodeTapBlock (+10 more)

### Community 34 - "VoiceCommandController"
Cohesion: 0.10
Nodes (15): AVAudioSession, CommandRecognizing, Outcome, Bool, Never, NSObjectProtocol, Task, TimeInterval (+7 more)

### Community 35 - "GitHubClient"
Cohesion: 0.11
Nodes (15): GitHubClient, .isAuthenticated, Data, HTTPURLResponse, T, URLRequest, FakeTransport, GitHubClientTests (+7 more)

### Community 36 - "AppLockCoordinator"
Cohesion: 0.09
Nodes (23): AnyObject, AppLockCoordinator, .biometryName, .isPINLockedOut, .pinLockoutRemaining, BiometricStep, needsPIN, unlocked (+15 more)

### Community 37 - ".parse()"
Cohesion: 0.08
Nodes (13): LanguageModelSession, BYOKExtractor, ExtractionText, Bool, .name, ExtractionTests, ExtractionTextTests, FakeCompletion (+5 more)

### Community 38 - "BiometricService"
Cohesion: 0.12
Nodes (13): BiometricEvaluating, DomainStateStoring, Data, BiometricService, .hasBaseline, Bool, Data, DomainStateTests (+5 more)

### Community 39 - "FileCache"
Cohesion: 0.08
Nodes (11): CatalogCache, Bool, TimeInterval, FileCache, .cacheDir, Bool, Data, URL (+3 more)

### Community 40 - "AppSettings"
Cohesion: 0.13
Nodes (16): AppSettings, .models, ReadingProfile, invalid, SettingsStore, .defaultURL, ClosedRange, Decoder (+8 more)

### Community 41 - "XCTest"
Cohesion: 0.10
Nodes (3): ContentSafetyKit, Pipeline, XCTest

### Community 42 - "LLMService"
Cohesion: 0.11
Nodes (17): LLMKeychainStore, LLMError, apiError, .errorDescription, noAPIKey, streamingNotSupported, unsupportedProvider, LLMSending (+9 more)

### Community 43 - "ReadAloudProfiles"
Cohesion: 0.11
Nodes (22): ReadAloudProfile, ReadAloudProfiles, .active, Bool, ClosedRange, Double, UUID, ReadAloudProfilesTests (+14 more)

### Community 44 - ".dismiss()"
Cohesion: 0.08
Nodes (27): AppLock, GitHubRepoPicker, .alreadyLinked, .body, LockScreen, PrivacyCover, .body, SecuritySettingsSection (+19 more)

### Community 45 - "ThemeNode"
Cohesion: 0.12
Nodes (14): Data, ThemeNode, EmbeddingModel, Data, Float, VectorCoding, EntityResolver, Resolution (+6 more)

### Community 46 - ".run()"
Cohesion: 0.09
Nodes (20): ActionTools, ApprovalDecision, approve, ask, decline, Bool, ApprovalPolicyTests, StubTool (+12 more)

### Community 47 - "SmartWardEngine"
Cohesion: 0.09
Nodes (23): Answer, SearchResult, SmartWardEngine, .context, Status, Bool, Double, Int (+15 more)

### Community 48 - "BackupView"
Cohesion: 0.08
Nodes (29): BackupView, .body, .canCreate, Bool, Data, Error, LibraryArchive, Result (+21 more)

### Community 49 - "LLMChatMessage"
Cohesion: 0.09
Nodes (20): LLMChatMessage, .text, .toolCalls, .toolResults, .text, toolCall, LLMToolResult, Role (+12 more)

### Community 50 - "GitHubDeviceFlow"
Cohesion: 0.09
Nodes (23): GitHubDeviceCode, GitHubDeviceFlow, GitHubDeviceFlowError, denied, .errorDescription, expired, failed, notConfigured (+15 more)

### Community 51 - "CatalogEntry"
Cohesion: 0.13
Nodes (15): Hashable, Architecture, CatalogCacheData, CatalogEntry, CatalogResponse, ModelRole, chat, extract (+7 more)

### Community 52 - "FallbackLLM"
Cohesion: 0.15
Nodes (15): FallbackLLM, Alternatives, AsyncThrowingStream, Bool, Error, Int, CallRecorder, FallbackLLMTests (+7 more)

### Community 53 - "HTTPTransport"
Cohesion: 0.10
Nodes (18): HTTPTransport, Bool, SpeechClient, Bool, Data, Double, UInt32, URL (+10 more)

### Community 54 - "GraphView"
Cohesion: 0.09
Nodes (29): Color, .body, ThemeStyle, Connection, .id, GraphView, .asList, .body (+21 more)

### Community 55 - ".aggregate()"
Cohesion: 0.16
Nodes (8): AggregatedEdge, AggregatedGraph, AggregatedNode, GraphExporter, Int, URL, GraphExporterTests, Int

### Community 56 - "ShimObjectState"
Cohesion: 0.16
Nodes (12): M, BlobSlot, LinkSlot, pending, resolved, ShimObjectState, AnyModel, AnyObject (+4 more)

### Community 57 - "VectorIndex"
Cohesion: 0.17
Nodes (12): entries, CodableEntry, Entry, Bool, Chunk, Data, Float, Int (+4 more)

### Community 58 - "View"
Cohesion: 0.11
Nodes (30): Section, entities, relations, ActionApprovalSettingsSection, .body, KnowledgeGraphSettingsSection, .body, .providersWithKeys (+22 more)

### Community 59 - "BriefError"
Cohesion: 0.09
Nodes (25): BriefDiff, BriefError, empty, .errorDescription, notPending, outdated, unchanged, Line (+17 more)

### Community 60 - "server.py"
Cohesion: 0.08
Nodes (27): argparse, datetime, glob, http_server, io, json, Kokoro, kokoro_onnx (+19 more)

### Community 61 - "StrategyItemKind"
Cohesion: 0.11
Nodes (15): .kind, StrategyItemKind, actionItem, assumption, decision, openQuestion, risk, .definition (+7 more)

### Community 62 - "PersistentModel"
Cohesion: 0.11
Nodes (20): Hasher, KnowledgeSchema, .schema, PersistentModel, .shimEntity, Attribute, DeleteRule, cascade (+12 more)

### Community 63 - "RawItem"
Cohesion: 0.14
Nodes (13): FeedIngest, Result, Bool, Date, Error, Int, Source, TimeInterval (+5 more)

### Community 64 - "SharedInbox"
Cohesion: 0.12
Nodes (14): SharedInbox, .itemsDirectory, .projectsFile, SharedItem, SharedProject, Date, JSONDecoder, JSONEncoder (+6 more)

### Community 65 - "LocalLLMEngine"
Cohesion: 0.12
Nodes (11): LLM, LocalLLMKit, LocalLLMEngine, Bool, Int, Never, Task, URL (+3 more)

### Community 66 - "LocalizedError"
Cohesion: 0.07
Nodes (29): LocalizedError, LocalLLMError, busy, .errorDescription, loadFailed, notLoaded, timeout, CatalogError (+21 more)

### Community 67 - "say()"
Cohesion: 0.12
Nodes (7): note(), say(), URL, SettingsError, .errorDescription, unknownProfile, Bool

### Community 68 - "SQLiteDatabase"
Cohesion: 0.10
Nodes (18): CSQLite, CustomStringConvertible, OpaquePointer, Bool, Void, SQLiteDatabase, SQLiteError, .description (+10 more)

### Community 69 - "SourceKind"
Cohesion: 0.10
Nodes (23): .sourceKind, SourceKind, arxiv, githubReleases, githubRepo, hfPapers, hn, .isPolled (+15 more)

### Community 70 - "GraphSnapshot"
Cohesion: 0.17
Nodes (17): CGFloat, Edge, ForceLayout, GraphSnapshot, Node, Point, Scope, all (+9 more)

### Community 71 - ".extract()"
Cohesion: 0.15
Nodes (8): ArticleExtractor, Bool, Document, Element, URL, ArticleExtractorTests, SwiftSoup, Unicode

### Community 72 - "SpeechCommandRecognizer"
Cohesion: 0.15
Nodes (12): RequestBox, SpeechCommandRecognizer, AVAudioNodeTapBlock, AVAudioPCMBuffer, Bool, NSError, NSObjectProtocol, SFSpeechAudioBufferRecognitionRequest (+4 more)

### Community 73 - "RetrievalKit"
Cohesion: 0.10
Nodes (3): GraphKit, GraphRetrievalKit, RetrievalKit

### Community 74 - "XCTestCase"
Cohesion: 0.08
Nodes (10): GraphViewKit, BundledResourcesTests, CatalogTypesTests, Bool, Int, TopKTests, NormalizedKeyTests, SampleLibraryTests (+2 more)

### Community 75 - "LLMStreamEvent"
Cohesion: 0.15
Nodes (12): LLMStreamEvent, completed, textDelta, AsyncThrowingStream, Error, OpenAIStreamAccumulator, PartialToolCall, SSE (+4 more)

### Community 76 - "ConversationView"
Cohesion: 0.11
Nodes (17): ActionConfirmationCard, .body, ConversationView, .body, .messages, .missingKeyWarning, .voiceStatus, .voiceStatusText (+9 more)

### Community 77 - "VoiceConversationController"
Cohesion: 0.18
Nodes (9): Bool, Never, SFSpeechAudioBufferRecognitionRequest, SFSpeechRecognitionTask, Task, Timer, Void, VoiceConversationController (+1 more)

### Community 78 - "PolitenessGate"
Cohesion: 0.16
Nodes (13): PolitenessGate, Data, Date, HTTPURLResponse, Int, TimeInterval, URL, URLRequest (+5 more)

### Community 79 - "WireModels.swift"
Cohesion: 0.14
Nodes (22): Data, AnthropicContentBlock, AnthropicMessage, AnthropicRequest, AnthropicResponse, AnthropicUsage, CodingKeys, completionTokens (+14 more)

### Community 80 - "CappedFetch"
Cohesion: 0.17
Nodes (15): CappedFetch, Router, Bool, CheckedContinuation, Data, Error, HTTPURLResponse, Int (+7 more)

### Community 81 - "IngestError"
Cohesion: 0.12
Nodes (14): IngestError, backingOff, disallowedByRobots, .errorDescription, http, invalidResponse, invalidURL, notAFeed (+6 more)

### Community 82 - "OnboardingProposal"
Cohesion: 0.12
Nodes (18): OnboardingProposal, .schema, ProjectProposal, .id, SourceProposal, .id, OnboardingReviewView, .body (+10 more)

### Community 83 - "VoiceCommandTests"
Cohesion: 0.14
Nodes (3): StaticString, UInt, VoiceCommandTests

### Community 84 - "Phase 5: Hardening"
Cohesion: 0.14
Nodes (24): Empty States and Accessibility, App Lock (Face ID/Touch ID with PIN fallback), BM25 Lexical Search (compound tokens kept whole), Bounded-heap Top-K Rankings, Device Measurement (Instruments signposts), docs/DEVICE_TESTING.md, Export (Settings to Export), GraphML Export (Gephi or yEd) (+16 more)

### Community 85 - ".refresh()"
Cohesion: 0.13
Nodes (19): .body, IngestController, Bool, Int, Source, UUID, Void, SourceDetailView (+11 more)

### Community 86 - "Pipeline module (ingestion, graph, searc"
Cohesion: 0.14
Nodes (23): ArticleIndexer (search index built and updated in place), DigestBuilder (clustering, ranking, tiered summaries), EmbeddingModel (vectors never compared across models), EntityResolver (names resolve to one node), GraphEditing (merge and split, writes user aliases), GraphExport (GraphML via GraphKit), GraphIndexer (extraction routing tiers, D2/D5), OnDeviceKit GraphKit (+15 more)

### Community 87 - "Library"
Cohesion: 0.24
Nodes (22): AsyncParsableCommand, Add, Ask, Digest, Ingest, Library, List, Profile (+14 more)

### Community 88 - "OpenAITTSEngine"
Cohesion: 0.22
Nodes (11): AVAudioPlayerDelegate, OpenAITTSEngine, PrefetchedClip, Error, Float, NSRange, TimeInterval, Timer (+3 more)

### Community 89 - "AVFoundation"
Cohesion: 0.11
Nodes (4): AVFoundation, MediaPlayer, Speech, VoiceLoopKit

### Community 90 - "Invariant D5: Private content never goes"
Cohesion: 0.12
Nodes (22): ArticleExtractor (SwiftSoup HTML to clean text), ContextPolicy (provider-context filter), Invariant D5: Private content never goes to a BYOK provider, Plan Decision IDs D1-D6 (referenced in code), Invariant: extraction routing lives in GraphIndexer.tiers(for:), GitHubClient (GET-only), GitHubTokenStore (device-only Keychain), IngestKit (source ingestion and GitHub) (+14 more)

### Community 91 - "PINService"
Cohesion: 0.15
Nodes (11): AppLockCoordinator, Outcome, denied, unlocked, Bool, PINService, .isLockedOut, .lockoutRemaining (+3 more)

### Community 92 - "PINAttemptResult"
Cohesion: 0.18
Nodes (12): PINAttemptResult, incorrect, lockedOut, success, PINLockout, .isLockedOut, PINLockoutStore, Bool (+4 more)

### Community 93 - "ElevenLabsTTSEngine"
Cohesion: 0.23
Nodes (11): ElevenLabsTTSEngine, PrefetchedClip, Double, Error, Float, NSRange, TimeInterval, Timer (+3 more)

### Community 94 - "SourceFetcher"
Cohesion: 0.21
Nodes (8): SourceDescriptor, SourceFetcher, Bool, Data, HTTPURLResponse, Source, UUID, SourceFetcherTests

### Community 95 - ".body()"
Cohesion: 0.15
Nodes (6): DigestPrompt, DigestSummary, DigestSummaryRequest, Excerpt, UntrustedText, FoundationModelsArticleSummarizer

### Community 96 - ".outcome()"
Cohesion: 0.14
Nodes (10): Outcome, fail, listen, speak, StartBlocker, missingKey, needsAutoApprove, Bool (+2 more)

### Community 97 - "CodingKeys"
Cohesion: 0.10
Nodes (21): CodingKey, CodingKeys, defaultBranch, description, fullName, htmlURL, isPrivate, pushedAt (+13 more)

### Community 98 - "LoopbackHTTPServer"
Cohesion: 0.17
Nodes (10): Darwin, Glibc, LoopbackHTTPServer, ResponseBox, ServerError, cannotBind, .errorDescription, Data (+2 more)

### Community 99 - "GraphRAG"
Cohesion: 0.16
Nodes (21): B1 GraphRAG over the SwiftData graph, B4 Graph view drawn natively in SwiftUI, C3 GraphRetrievalKit needs an injectable entity index, FR-11 GraphRAG every turn with why-retrieved, FR-14 Full-text, semantic and graph-expanded search, FR-15 Interactive offline graph view, FR-18 Encrypted export and import, FR-20 App Intents and Shortcuts (+13 more)

### Community 100 - ".analyze()"
Cohesion: 0.16
Nodes (6): EdgeSpec, Extraction, GraphDisplay, KnowledgeGraphExtractor, NodeSpec, KnowledgeGraphExtractorTests

### Community 101 - "Dependency"
Cohesion: 0.23
Nodes (3): Dependency, ManifestParser, ManifestParserTests

### Community 102 - "InterestModel"
Cohesion: 0.17
Nodes (10): Interest, InterestModel, .isEmpty, Bool, Float, Triage, Float, TriageTests (+2 more)

### Community 103 - "CodingKeys"
Cohesion: 0.13
Nodes (18): CodingKeys, architecture, completion, contextLength, id, image, inputModalities, lastRefreshed (+10 more)

### Community 104 - ".energies()"
Cohesion: 0.18
Nodes (8): PCMEnergyAnalyzer, AVAudioPCMBuffer, Float, Int, PCMEnergyAnalyzerTests, AVAudioPCMBuffer, Double, Float

### Community 106 - "DigestCluster"
Cohesion: 0.20
Nodes (13): ArticleRef, Digest, .clusters, DigestCluster, ProjectRef, Bool, Date, Double (+5 more)

### Community 107 - "HybridSearchIndex"
Cohesion: 0.21
Nodes (11): HybridSearchIndex, .documentCount, .documentIDs, .needsRebuild, SearchDocument, Bool, Float, Int (+3 more)

### Community 108 - "Parent"
Cohesion: 0.21
Nodes (9): Child, LinuxSwiftDataTests, Parent, Bool, Data, Date, URL, UUID (+1 more)

### Community 109 - "AskStrategistIntent"
Cohesion: 0.16
Nodes (16): AppIntent, AppShortcut, AppShortcutsProvider, AudioPlaybackIntent, IntentAuthenticationPolicy, IntentResult, LocalizedStringResource, ParameterSummary (+8 more)

### Community 110 - "Ingestion pipeline: fetch, clean, triage"
Cohesion: 0.22
Nodes (19): ArticleExtractor, BGTaskScheduler background tasks, FR-1 Add, edit, disable and remove sources, FR-22 GitHub integration and repo sync, FR-2 Fetch new items manually and in background, FR-3 Share extension ingestion, GitHub option A: paste repo links only, GitHubClient (+11 more)

### Community 111 - "BYOKLLMKit"
Cohesion: 0.16
Nodes (19): BiometricLockKit, BYOKLLMKit, C1 Anthropic SSE streaming is missing from BYOKLLMKit, CloudKit-compatible schema rules, Evaluation harness, FR-16 BYOK key management and model picker, FR-19 PIN and biometric app lock, Inference tiers T0-T3 (+11 more)

### Community 112 - "PriceBook"
Cohesion: 0.18
Nodes (10): Line, .id, Price, PriceBook, Bool, Double, Int, Calendar (+2 more)

### Community 113 - ".fetch()"
Cohesion: 0.15
Nodes (10): FetchError, .errorDescription, http, invalidKey, unreadable, ProviderModelFetcher, Data, Int (+2 more)

### Community 114 - "ModelCatalogController"
Cohesion: 0.17
Nodes (12): BudgetSettings, .current, FallbackModelsRow, .body, ModelCatalogController, .fallback, Bool, Date (+4 more)

### Community 115 - "PackageDescription"
Cohesion: 0.11
Nodes (3): CompilerPluginSupport, PackageDescription, Package

### Community 116 - ".hasKey()"
Cohesion: 0.28
Nodes (5): Bool, LLMKeychainStoreTests, ProviderKeyRow, .body, Void

### Community 117 - ".fetchURL()"
Cohesion: 0.22
Nodes (6): SourceEndpoint, URL, SourceEndpointTests, URL, AddSourceToolTests, .storedURL

### Community 118 - ".load()"
Cohesion: 0.22
Nodes (10): SampleLibrary, Size, SplitMix, Bool, Date, Double, Float, Int (+2 more)

### Community 119 - ".check()"
Cohesion: 0.16
Nodes (4): VoiceCommandHelp, StaticString, UInt, VoiceProjectCommandTests

### Community 120 - "HTTPResponse"
Cohesion: 0.18
Nodes (9): ServiceBox, HTTPRequest, HTTPResponse, SettingsService, Bool, Data, Double, Encodable (+1 more)

### Community 121 - "ProjectArticlesTests"
Cohesion: 0.30
Nodes (6): ProjectArticlesTests, Date, Double, Int, Source, World

### Community 122 - "PipelineController"
Cohesion: 0.17
Nodes (14): .body, FoundationModelsRelevanceJudge, PipelineController, .indexesWhileOpen, .isIndexingWhileOpen, Bool, Date, Int (+6 more)

### Community 123 - "SmartWardKit.KnowledgeStore (SwiftData m"
Cohesion: 0.18
Nodes (17): Invariant: new models and properties go into LibraryArchive in the same change, Invariant: schema stays CloudKit-compatible (PLAN section 4), DailyBudget (background provider spend cap), Invariant: strength and weight are derived, not stored counters, EncryptedBackup (single-file library backup), Invariant: enum-backed fields store raw String with typed fallback property, KnowledgeSchema.models (schema registry), SmartWardKit.KnowledgeStore (SwiftData models and services) (+9 more)

### Community 124 - "PerfTrace"
Cohesion: 0.21
Nodes (11): DispatchTime, PerfTrace, Sample, Summary, Date, Double, Int, StaticString (+3 more)

### Community 125 - "Article (SwiftData model)"
Cohesion: 0.15
Nodes (17): Article (SwiftData model), D1 Day-one onboarding interview, FeedFetcher, FR-0 Onboarding interview, FR-23 Dependency radar, FR-4 Triage by relevance to profile and projects, FR-9 Projects with a living Project Brief, GitHubReleases adapter (+9 more)

### Community 126 - "ThemeNode (SwiftData model)"
Cohesion: 0.19
Nodes (17): B2 Never auto-merge differing version tokens, C2 BYOKLLMKit lacks tool calling and structured output, C7 Explicit Mention join entity replaces many-to-many, Conversation indexing pipeline, Digest pipeline, Entity-resolution eval: false-merge rate under 2%, EntityAlias (SwiftData model), EntityResolver (+9 more)

### Community 127 - "StreamDelegate"
Cohesion: 0.22
Nodes (12): LinuxStreamedBytes, StreamDelegate, AsyncThrowingStream, CheckedContinuation, Data, Error, URLRequest, URLResponse (+4 more)

### Community 128 - "Coordinator"
Cohesion: 0.18
Nodes (10): Coordinator, GraphVisualizationView, Void, UIViewRepresentable, WKNavigation, WKNavigationDelegate, WKScriptMessage, WKScriptMessageHandler (+2 more)

### Community 129 - "ContextAssembler"
Cohesion: 0.21
Nodes (6): ContextAssembler, Int, HeuristicTokenEstimator, TokenEstimating, ContextAssemblerTests, Float

### Community 130 - "LexicalIndex"
Cohesion: 0.18
Nodes (5): LexicalIndex, .count, Double, Int, LexicalIndexTests

### Community 131 - "GitHubAccount"
Cohesion: 0.16
Nodes (10): GitHubTokenStore, .fileURL, Bool, URL, GitHubAccount, .client, .hasToken, Bool (+2 more)

### Community 132 - "ConversationMode"
Cohesion: 0.12
Nodes (15): .mode, ConversationMode, brainstorm, critique, onboarding, researchPlan, weeklyReview, modeLabel() (+7 more)

### Community 133 - "ReadoutSegment"
Cohesion: 0.24
Nodes (6): ReadoutSegment, ArticleBriefing, SegmentBuilder, Digest, Int, SpokenAnswer

### Community 134 - "Approval Before Actions"
Cohesion: 0.18
Nodes (17): add_source Tool, Add to SmartWard (Share Sheet), App Shell (Tabs, Projects, Settings), Approval Before Actions, Background Refresh (hourly polling, charging, system progress), BYOK Key Settings (bring your own keys), Four Strategist Chat Modes, Daily Budget (switches background work to on-device when spent) (+9 more)

### Community 135 - "Strategist Layer"
Cohesion: 0.20
Nodes (16): BriefService living document watermark, C6 One Strategist with a tool-use loop and modes, Conversation (SwiftData model), ConversationCompactor rolling summary, FR-10 Project-scoped conversations with modes, FR-12 Strategist tool set, Message (SwiftData model), ModeSelector (+8 more)

### Community 136 - ".segments()"
Cohesion: 0.20
Nodes (5): Locale, ArticleReadout, Builder, .current, TimeZone

### Community 137 - "SpeechService"
Cohesion: 0.17
Nodes (8): ObservableObject, SpeechService, AVSpeechSynthesisVoice, AVSpeechSynthesizer, AVSpeechUtterance, Bool, Float, Void

### Community 138 - "SearchHit"
Cohesion: 0.16
Nodes (13): OptionSet, MatchKind, RankedDocument, SearchHit, .id, Double, MatchBadge, .body (+5 more)

### Community 139 - ".check()"
Cohesion: 0.19
Nodes (6): BoundaryContext, spiritualGuidance, standard, BoundaryDetector, Bool, BoundaryDetectorTests

### Community 140 - "Chunker"
Cohesion: 0.21
Nodes (5): Chunker, Chunk, Document, Int, ChunkerTests

### Community 141 - ".check()"
Cohesion: 0.22
Nodes (3): StaticString, UInt, VoiceBriefingCommandTests

### Community 142 - "RootView"
Cohesion: 0.13
Nodes (13): ChatListView, .body, ProjectsView, ComingSoonView, .body, RootView, .shouldListenByVoice, .tabs (+5 more)

### Community 143 - "BackgroundWork"
Cohesion: 0.16
Nodes (9): App, BGContinuedProcessingTask, Scene, SmartWardApp, .body, BackgroundWork, Bool, Date (+1 more)

### Community 144 - "SmartWard (iOS Application Target)"
Cohesion: 0.23
Nodes (15): App Lock: Face ID with Grace Period, App Lock PIN Fallback, App Switcher Privacy Cover, SmartWard App Icon (product icon image), AppIcon Asset Catalog Name, AppLock (SmartWardKit Library Product), BiometricLockKit (OnDeviceKit Library Product), BYOKLLMKit (OnDeviceKit Library Product) (+7 more)

### Community 145 - "VoiceLoopConfig"
Cohesion: 0.21
Nodes (6): Int, Bool, Float, TimeInterval, VoiceLoopConfig, VoiceLoopConfigTests

### Community 146 - ".seededEngine()"
Cohesion: 0.17
Nodes (5): EngineTests, FakeChat, Data, HTTPURLResponse, URLRequest

### Community 147 - ".makeFixture()"
Cohesion: 0.30
Nodes (4): ArticleReadoutTests, Fixture, Bool, Int

### Community 148 - "IndexingDetailsView"
Cohesion: 0.18
Nodes (11): IndexingDetailsView, .body, .budget, .budgetLine, .graph, .onDeviceLine, .pauseLine, .providerLine (+3 more)

### Community 149 - "VoiceSettings"
Cohesion: 0.17
Nodes (12): AVSpeechSynthesisVoice, Float, VoiceSettings, .current, .reading, .readingScope, VoiceSettingsSection, .body (+4 more)

### Community 150 - "SmartWardShare (Share Extension Target)"
Cohesion: 0.22
Nodes (14): App Group Registration (group.com.intelligentdesignsllc.smartward), Share Extension Safari Capture Path, SmartWard/SmartWard.entitlements, App Group Entitlement (shared container app ↔ extension), com.intelligentdesignsllc.smartward Bundle Identifier, Bundle ID Prefix com.intelligentdesignsllc, PLAN FR-3 (Share Extension Requirement), ShareExtension/SmartWardShare.entitlements (+6 more)

### Community 151 - "Prompt-injection defense"
Cohesion: 0.22
Nodes (14): Confirmation chips for side-effecting tools, D4 One-tap GitHub sign-in, PAT advanced, FR-17 Usage and cost ledger with daily cap, GitHub App rejected: needs a token-exchange backend, GitHub option B: fine-grained PAT, GitHub option C: OAuth device flow, Prompt-injection defense, Keychain storage (+6 more)

### Community 152 - "ShareModel"
Cohesion: 0.20
Nodes (9): NSExtensionContext, ShareModel, .canSave, ShareView, .body, ShareViewController, Bool, UUID (+1 more)

### Community 153 - ".check()"
Cohesion: 0.25
Nodes (4): CrisisDetector, CrisisPattern, Bool, CrisisDetectorTests

### Community 154 - "OpenAITTSEngineTests"
Cohesion: 0.20
Nodes (4): Data, Double, http, OpenAITTSEngineTests

### Community 155 - "AppLockPolicy"
Cohesion: 0.21
Nodes (7): AppLockPolicy, PINRules, Bool, Date, TimeInterval, AppLockPolicyTests, PINRulesTests

### Community 156 - "ModelContainer"
Cohesion: 0.22
Nodes (9): ModelContainer, .mainContext, .version, Data, Int, UUID, AppStore, Error (+1 more)

### Community 157 - "Anchor"
Cohesion: 0.14
Nodes (12): Anchor, details, note, paragraph, relevance, summary, themes, title (+4 more)

### Community 158 - "ModelFallback"
Cohesion: 0.23
Nodes (7): ModelFallback, Bool, ModelFallbackTests, .catalog, Bool, Double, Int

### Community 159 - "AppLockController"
Cohesion: 0.19
Nodes (9): ScenePhase, AppLockController, .handsFreeWindow, .isEnabled, .policy, Bool, Date, TimeInterval (+1 more)

### Community 160 - "ArticleReaderView"
Cohesion: 0.15
Nodes (12): ProjectRouteView, ArticleReaderView, .fullTextBanner, .isReading, .metadata, .originalURL, .paragraphs, Bool (+4 more)

### Community 161 - "SmartWard XcodeGen Project Spec"
Cohesion: 0.22
Nodes (13): DEVELOPMENT_TEAM Signing Setup, GitHub OAuth Device Flow Sign-In, iPhone 15 Pro / iOS 26 / Apple Intelligence Device Requirement, One-Time Device Setup, OpenRouter API Key During Onboarding, Apple Intelligence-Capable Device Floor (iPhone 15 Pro+), Automatic Code Sign Style, iOS 26.0 Deployment Target (+5 more)

### Community 162 - "NSObject"
Cohesion: 0.18
Nodes (11): NSObject, Error, XMLParser, XMLParserRecorder, FeedXMLDelegate, RedirectPolicy, HTTPURLResponse, URLRequest (+3 more)

### Community 163 - "Handler"
Cohesion: 0.41
Nodes (6): Output, Handler, Router, .handlerNames, Context, Float

### Community 164 - "PINFileSecretStore"
Cohesion: 0.26
Nodes (6): PINFileSecretStore, .directory, Bool, Data, URL, .isPINSetup

### Community 165 - ".score()"
Cohesion: 0.24
Nodes (3): Float, CosineSimilarityTests, LocalBackendsLiveTests

### Community 166 - ".check()"
Cohesion: 0.24
Nodes (3): StaticString, UInt, VoiceHandsFreeCommandTests

### Community 167 - "RefreshEagerness"
Cohesion: 0.17
Nodes (13): BackgroundRefreshSettingsSection, .eagerness, .isRefreshing, RefreshEagerness, .current, frequent, .id, .interval (+5 more)

### Community 168 - "EchoHandler"
Cohesion: 0.26
Nodes (4): AgentRouteKit, EchoHandler, RouterTests, Float

### Community 169 - "Accessibility Verification Pass"
Cohesion: 0.24
Nodes (12): Accessibility Verification Pass, CI Simulator Test Pipeline, Daily Budget Set to $0.25 Exhaustion Test, Device Testing Strategy, Largest Text Sizes / Dynamic Type Clipping Check, Onboarding Under 5 Minutes (Phase 1 Exit Criterion), Phase 5 Exit Criteria, A Real-Use Pass (+4 more)

### Community 170 - "GraphRAG Latency Budget (NFR-4: p95 unde"
Cohesion: 0.29
Nodes (12): -SmartWardDeveloper YES Launch Argument, Developer Sample Library (100,000 chunks / 3,000 themes / 30,000 connections, ~250 MB), Graph Snapshot Signpost Interval, GraphRAG Latency Budget (NFR-4: p95 under 500 ms at 100k chunks), GraphRAG Signpost Interval, Instruments Points of Interest Profiling, Latency Check (20 chat-style questions, p50/p95 report), Release Build Requirement for Latency Measurement (+4 more)

### Community 171 - "ShimKey"
Cohesion: 0.18
Nodes (7): KeyedEncodingContainer, RowDecoder, Decoder, ShimKey, .intValue, Int, T

### Community 172 - "KeychainLockoutStore"
Cohesion: 0.35
Nodes (4): KeychainLockoutStore, State, Double, Int

### Community 175 - "Refusal"
Cohesion: 0.23
Nodes (9): BriefingGate, Conditions, Refusal, appLocked, lockScreenOff, .message, needsUnlock, Bool (+1 more)

### Community 176 - ".text()"
Cohesion: 0.24
Nodes (5): RunSummary, Bool, Int, TimeInterval, RunSummaryTests

### Community 177 - "StepProgress"
Cohesion: 0.21
Nodes (8): StepProgress, .isDeterminate, .percent, Bool, Int, StepProgressTests, ActivityBar, .body

### Community 178 - "SeededRandom"
Cohesion: 0.21
Nodes (7): PerformanceTests, SeededRandom, TimeInterval, UInt64, Void, TopKTests, RandomNumberGenerator

### Community 179 - "Scenario"
Cohesion: 0.33
Nodes (6): Attack, RecordingFetcher, RedTeamTests, Scenario, Bool, URL

### Community 180 - "DeveloperView"
Cohesion: 0.27
Nodes (7): DeveloperSettings, .isEnabled, DeveloperView, .body, .sampleLoaded, Bool, Double

### Community 181 - "VoiceSpeaker"
Cohesion: 0.20
Nodes (6): AppAudio, Bool, Bool, Float, VoiceSpeaker, .isBusy

### Community 182 - ".start()"
Cohesion: 0.20
Nodes (10): BriefingLauncher, .lockScreenAllowed, Refusal, .errorDescription, gate, libraryUnavailable, nothingUnread, Bool (+2 more)

### Community 183 - "ProjectEntity"
Cohesion: 0.29
Nodes (8): AppEntity, DisplayRepresentation, EntityQuery, ProjectEntity, .displayRepresentation, ProjectQuery, UUID, TypeDisplayRepresentation

### Community 184 - "What the Simulator Can't Show"
Cohesion: 0.31
Nodes (11): Apple Intelligence On-Device Item Triage, Background Work via BGTaskScheduler, On-Device Theme Extraction in Reader, Overnight Processing Digest Notification, com.intelligentdesignsllc.smartward.processing Task Identifier, Shortcuts App Intents (Open digest / Add a source), What the Simulator Can't Show, Siri "Ask SmartWard" Voice Answer (+3 more)

### Community 185 - "Inference Layer"
Cohesion: 0.25
Nodes (11): AppleFMKit, C4 ODK core packages are iOS-only, D3 iPhone 15 Pro minimum device, FR-21 Mac companion with CloudKit sync, Inference Layer, LocalLLMKit dropped from scope, NFR-11 Platform targets and device floor, NFR-1 Offline operation (+3 more)

### Community 186 - "ContextAssembler token budget and fencin"
Cohesion: 0.27
Nodes (11): B3 Extraction routing by content class, BYOKExtractor, ContextAssembler token budget and fencing, D2 Conversations may be extracted by BYOK, D5 Private repos extracted on-device only, EntityExtracting protocol, FoundationModelsExtractor, KnowledgeGraphExtractor not used (therapy vocabulary) (+3 more)

### Community 187 - "BYOKFileSecretStore"
Cohesion: 0.33
Nodes (5): BYOKFileSecretStore, .directory, Bool, Data, URL

### Community 188 - ".parseSSELine()"
Cohesion: 0.27
Nodes (4): SSEEvent, delta, ignore, SSEParsingTests

### Community 189 - "TTSError"
Cohesion: 0.18
Nodes (9): Data, Int, TTSError, decodeFailed, emptyAudio, .errorDescription, http, missingKey (+1 more)

### Community 190 - "GitHubError"
Cohesion: 0.20
Nodes (10): GitHubError, .errorDescription, http, invalidResponse, notFound, rateLimited, unauthorized, Date (+2 more)

### Community 191 - ".score()"
Cohesion: 0.24
Nodes (6): Date, Double, TimeInterval, ThemeStrength, TimeInterval, ThemeStrengthTests

### Community 192 - ".decode()"
Cohesion: 0.24
Nodes (3): project, OnboardingSynthesizer, OnboardingSynthesizerTests

### Community 193 - ".check()"
Cohesion: 0.29
Nodes (3): StaticString, UInt, VoiceFindCommandTests

### Community 194 - ".canonicalize()"
Cohesion: 0.22
Nodes (6): DateFormatter, ISO8601DateFormatter, CanonicalURL, FeedDate, URL, CanonicalURLTests

### Community 195 - "BiometryType"
Cohesion: 0.20
Nodes (6): BiometryType, .displayName, faceID, none, opticID, touchID

### Community 197 - "FakeCompleter"
Cohesion: 0.27
Nodes (5): Entity, FakeCompleter, StructuredOutputTests, AsyncThrowingStream, Error

### Community 198 - "TopK"
Cohesion: 0.40
Nodes (4): Bool, Element, Int, TopK

### Community 200 - "TopK"
Cohesion: 0.40
Nodes (4): Bool, Element, Int, TopK

### Community 201 - "CodingKeys"
Cohesion: 0.20
Nodes (10): CodingKeys, change, filter, kind, number, on, order, summaryOnly (+2 more)

### Community 202 - ".check()"
Cohesion: 0.31
Nodes (3): BriefingGateTests, Bool, TimeInterval

### Community 203 - "GitHubProjectSection"
Cohesion: 0.22
Nodes (9): GitHubProjectSection, .body, .dependencies, .repoLinks, EditLinkView, .body, .trimmed, .body (+1 more)

### Community 204 - "StrategistCore (tool loop, prompts, brie"
Cohesion: 0.31
Nodes (9): Invariant: network or durable-state tools must return an ActionRequest, ActionRequest (confirmation(for:) contract), OnDeviceKit BYOKLLMKit, ModelFallback (FallbackLLM over ModelCatalogKit), StrategistCore (tool loop, prompts, brief, fallback), StrategistRunner (tool-calling loop), Invariant: every strategist turn must end (toolChoice none, errors as results), Cost Controls (Settings to Usage and budget) (+1 more)

### Community 205 - "Packages/SmartWardKit (local SPM package"
Cohesion: 0.25
Nodes (9): AppLock module (AppLockPolicy, AppLockCoordinator, PINRules), OnDeviceKit BiometricLockKit, GitNexus code intelligence (impact before edit, detect-changes before commit), Logic-in-Package Convention (swift test without a simulator), OnDeviceKit PINLockKit, ShareExtension/ (never opens the SwiftData store), ShareInbox (App Group JSON inbox, dependency-free), SmartWard/ (SwiftUI iOS app) (+1 more)

### Community 206 - "SmartWardKit (Local Swift Package)"
Cohesion: 0.31
Nodes (9): Background Extraction Stays On-Device Until Midnight, JSON / GraphML / Markdown Export Formats, Private Local Address Rejection (192.168.1.1), Wipe to Restore Backup Test, IngestKit (SmartWardKit Library Product), KnowledgeStore (SmartWardKit Library Product), Pipeline (SmartWardKit Library Product), SmartWardKit (Local Swift Package) (+1 more)

### Community 207 - "NLEmbeddingProvider"
Cohesion: 0.22
Nodes (6): NLEmbedding, NLLanguage, NLEmbeddingProvider, .dimension, Float, Int

### Community 208 - "FakeEmbeddingProvider"
Cohesion: 0.31
Nodes (5): FakeEmbeddingProvider, Float, Int, Substring, GraphRetrieverTests

### Community 209 - "ShareSheet"
Cohesion: 0.31
Nodes (5): ShareSheet, Any, Context, UIActivityViewController, WebKit

### Community 211 - "RobotsRules"
Cohesion: 0.39
Nodes (4): RobotsRules, Rule, Bool, RobotsRulesTests

### Community 212 - "ModelConfiguration"
Cohesion: 0.31
Nodes (8): CloudKitDatabase, automatic, none, `private`, ModelConfiguration, .defaultStoreURL, Bool, URL

### Community 213 - "GraphRunStats"
Cohesion: 0.31
Nodes (5): GraphRunStats, .isEmpty, .onDeviceSecondsPerCall, .providerSecondsPerCall, Double

### Community 214 - ".documents()"
Cohesion: 0.31
Nodes (4): IncrementalIndexTests, Int, Range, Sequence

### Community 215 - "LexicalIndex"
Cohesion: 0.28
Nodes (3): LexicalIndex, .count, LexicalIndexTests

### Community 216 - "FakeEmbedder"
Cohesion: 0.36
Nodes (4): FakeEmbedder, .dimension, Int, HybridSearchTests

### Community 217 - "SourceKindOption"
Cohesion: 0.25
Nodes (8): AppEnum, SourceKindOption, arxiv, feed, githubReleases, hackerNews, .kind, webPage

### Community 218 - ".withLock()"
Cohesion: 0.32
Nodes (5): os, .samples, SampleLock, R, State

### Community 220 - "ParsedFeed"
Cohesion: 0.32
Nodes (5): Entry, .url, ParsedFeed, Data, XMLParser

### Community 221 - "GitHubRepo"
Cohesion: 0.36
Nodes (5): GitHubRepo, .id, Bool, Document, RepoSnapshot

### Community 222 - ".allowsRedirect()"
Cohesion: 0.32
Nodes (4): PublicHost, Bool, URL, PublicHostTests

### Community 223 - "ArchiveError"
Cohesion: 0.25
Nodes (6): ArchiveError, .errorDescription, newerVersion, notAnArchive, Data, Int

### Community 224 - "FetchDescriptor"
Cohesion: 0.36
Nodes (6): FetchDescriptor, Int, Predicate, T, PartialKeyPath, SortDescriptor

### Community 225 - "Why"
Cohesion: 0.25
Nodes (8): Bool, Why, connected, .description, direct, fetched, .isGraphHop, named

### Community 226 - "Strength"
Cohesion: 0.29
Nodes (7): Strength, balanced, off, strict, .threshold, Double, TriageScore

### Community 227 - "Graph View"
Cohesion: 0.25
Nodes (8): Alias + Embedding Similarity Name Resolution, Chunk-level Citations for Mentions and Edges, Entity and Relation Extraction, Extraction and Entity Resolution, Graph View, Theme Rename/Merge/Split (user corrections win), Theme Scopes (all, two weeks, project, source), Uncertain Merge Review Queue

### Community 228 - "AppTab"
Cohesion: 0.25
Nodes (7): AppTab, chat, graph, projects, reading, today, .voiceTab

### Community 229 - "Failure"
Cohesion: 0.25
Nodes (8): Failure, engineUnavailable, .errorDescription, micNotReady, notResponding, onDeviceUnsupported, permissionDenied, unavailable

### Community 231 - "UntrustedText (body/attribute inside its"
Cohesion: 0.43
Nodes (7): RedTeamTests (zero unapproved side effects), Invariant: untrusted text only through UntrustedText inside its fence, UntrustedText (body/attribute inside its fence), Poisoned Article Corpus, Private-Content Policy (private repos stay on-device), Uniform Prompt Fence Escaping, Red-team Suite

### Community 233 - ".audioPlayerDidFinishPlaying()"
Cohesion: 0.29
Nodes (5): done, AVAudioPlayer, Bool, AVAudioPlayer, Bool

### Community 234 - "Provenance"
Cohesion: 0.29
Nodes (6): Provenance, graphHop, hybrid, vector, Bool, Int

### Community 236 - "ExtractedGraph"
Cohesion: 0.48
Nodes (3): Entity, ExtractedGraph, Relation

### Community 237 - ".graphML()"
Cohesion: 0.48
Nodes (4): GraphExport, Date, LibraryArchive, GraphExportTests

### Community 238 - ".update()"
Cohesion: 0.38
Nodes (4): LockWindow, Bool, UIWindow, UIWindowScene

### Community 239 - "DigestController"
Cohesion: 0.33
Nodes (5): DigestController, .notificationsEnabled, Bool, Digest, TimeInterval

### Community 240 - "Living Project Brief"
Cohesion: 0.53
Nodes (6): Invariant: brief text changes only through BriefEditing, BriefDiff (line diff of brief changes), BriefEditing (only path that changes brief text), Brief Line Diff (accept or reject), Living Project Brief, Suggest an Update

### Community 241 - "RepoSync.swift"
Cohesion: 0.47
Nodes (3): CommonCrypto, Crypto, CryptoKit

### Community 242 - "Edge"
Cohesion: 0.53
Nodes (3): Edge, Node, Float

### Community 243 - "GraphViewKitResources"
Cohesion: 0.33
Nodes (4): GraphViewKitResources, .cytoscapeJSURL, .graphHTMLURL, URL

### Community 244 - "TTSError"
Cohesion: 0.33
Nodes (6): Int, TTSError, decodeFailed, emptyAudio, .errorDescription, missingKey

### Community 245 - ".isLoopback()"
Cohesion: 0.40
Nodes (4): LocalAddress, notLoopback, Bool, URL

### Community 246 - "Chunk (SwiftData model)"
Cohesion: 0.80
Nodes (5): C5 Store vectors as binary Data, not JSON snapshots, Chunk (SwiftData model), Phase 0 embedding bake-off, FR-5 Chunk and embed on-device with model version, RetrievalKit

### Community 247 - "DecisionProviding protocol seam"
Cohesion: 0.50
Nodes (5): DecisionKit proposed ODK module, DecisionProviding protocol seam, Jev typed decision models, LangChain - What Is Jev?, T0 heuristics and embeddings

### Community 249 - "Phase"
Cohesion: 0.40
Nodes (5): Phase, idle, listening, speaking, thinking

### Community 250 - "Status"
Cohesion: 0.40
Nodes (5): Status, finished, idle, paused, playing

### Community 251 - "ArticleSummaryError"
Cohesion: 0.40
Nodes (5): ArticleSummaryError, declined, empty, .errorDescription, tooShort

### Community 252 - "VoiceSpeedChange"
Cohesion: 0.40
Nodes (4): VoiceSpeedChange, faster, normal, slower

### Community 253 - ".send()"
Cohesion: 0.50
Nodes (4): Data, HTTPURLResponse, URLRequest, wavBytes()

### Community 254 - "Apple Intelligence Preflight"
Cohesion: 0.40
Nodes (5): Apple Intelligence Preflight, Build and Package Test Commands, Onboarding Interview, Requirements (Xcode 26+, iOS 26+, iPhone 15 Pro+), XcodeGen (project.yml, generated xcodeproj)

### Community 255 - "Phase"
Cohesion: 0.40
Nodes (5): Phase, listening, off, starting, unavailable

### Community 256 - "VoiceReadingFilter"
Cohesion: 0.50
Nodes (4): VoiceReadingFilter, all, starred, unread

### Community 257 - "Scope"
Cohesion: 0.50
Nodes (4): Scope, .readoutScope, summary, whole

### Community 258 - "Answer"
Cohesion: 0.50
Nodes (4): Answer, failed, spoken, VoiceAsk

### Community 260 - "Refused"
Cohesion: 0.67
Nodes (3): Refused, device, provider

## Ambiguous Edges - Review These
- `Scale Performance Tests (100k chunks, 3k themes)` → `Device Measurement (Instruments signposts)`  [AMBIGUOUS]
  README.md · relation: conceptually_related_to

## Knowledge Gaps
- **698 isolated node(s):** `unlocked`, `denied`, `AgentRouteKit`, `toolUse`, `auto` (+693 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1308 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **14 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `Scale Performance Tests (100k chunks, 3k themes)` and `Device Measurement (Instruments signposts)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `String` connect `String` to `Project`, `JSONValue`, `.save()`, `RetrievedPassage`, `Article`, `ModelContext`, `VoiceConfirmationGate`, `KnowledgeStore`, `OllamaClient`, `.makeContainer()`, `DailyBudget`, `GraphIndexer`, `LLMResponse`, `Retriever`, `ArticleSummary`, `VoiceCommand`, `Plugin.swift`, `Set`, `VoiceContext`, `Sendable`, `StrategistRunner`, `ArticleReadoutController`, `LLMCompletionError`, `LibraryFixture`, `BiometricEvaluation`, `Identifiable`, `LLMRequest`, `ReadoutPlayback`, `LLMProvider`, `AnalyzerCommandRecognizer`, `VoiceCommandController`, `GitHubClient`, `AppLockCoordinator`, `.parse()`, `BiometricService`, `FileCache`, `AppSettings`, `LLMService`, `ReadAloudProfiles`, `.dismiss()`, `ThemeNode`, `.run()`, `SmartWardEngine`, `BackupView`, `LLMChatMessage`, `GitHubDeviceFlow`, `CatalogEntry`, `FallbackLLM`, `HTTPTransport`, `GraphView`, `.aggregate()`, `ShimObjectState`, `VectorIndex`, `View`, `BriefError`, `StrategyItemKind`, `PersistentModel`, `RawItem`, `SharedInbox`, `LocalLLMEngine`, `LocalizedError`, `say()`, `SQLiteDatabase`, `SourceKind`, `GraphSnapshot`, `.extract()`, `SpeechCommandRecognizer`, `LLMStreamEvent`, `ConversationView`, `VoiceConversationController`, `PolitenessGate`, `WireModels.swift`, `IngestError`, `OnboardingProposal`, `VoiceCommandTests`, `.refresh()`, `Library`, `OpenAITTSEngine`, `PINService`, `PINAttemptResult`, `ElevenLabsTTSEngine`, `SourceFetcher`, `.body()`, `.outcome()`, `CodingKeys`, `LoopbackHTTPServer`, `.analyze()`, `Dependency`, `InterestModel`, `CodingKeys`, `VoiceTranscriptTests`, `DigestCluster`, `HybridSearchIndex`, `Parent`, `AskStrategistIntent`, `PriceBook`, `.fetch()`, `ModelCatalogController`, `.hasKey()`, `.fetchURL()`, `.load()`, `.check()`, `HTTPResponse`, `ProjectArticlesTests`, `PipelineController`, `PerfTrace`, `StreamDelegate`, `Coordinator`, `ContextAssembler`, `LexicalIndex`, `GitHubAccount`, `ConversationMode`, `ReadoutSegment`, `.segments()`, `SpeechService`, `SearchHit`, `.check()`, `Chunker`, `.check()`, `RootView`, `BackgroundWork`, `VoiceLoopConfig`, `.seededEngine()`, `.makeFixture()`, `IndexingDetailsView`, `VoiceSettings`, `ShareModel`, `.check()`, `OpenAITTSEngineTests`, `AppLockPolicy`, `ModelContainer`, `ModelFallback`, `AppLockController`, `ArticleReaderView`, `NSObject`, `Handler`, `PINFileSecretStore`, `.check()`, `RefreshEagerness`, `EchoHandler`, `ShimKey`, `KeychainLockoutStore`, `PINLockoutTests`, `Refusal`, `.text()`, `StepProgress`, `SeededRandom`, `Scenario`, `DeveloperView`, `VoiceSpeaker`, `.start()`, `ProjectEntity`, `BYOKFileSecretStore`, `.parseSSELine()`, `TTSError`, `GitHubError`, `.decode()`, `.check()`, `.canonicalize()`, `BiometryType`, `FakeCompleter`, `.fromPastedURL()`, `CodingKeys`, `GitHubProjectSection`, `NLEmbeddingProvider`, `FakeEmbeddingProvider`, `RobotsRules`, `ModelConfiguration`, `GraphRunStats`, `.documents()`, `LexicalIndex`, `SourceKindOption`, `ElevenLabsTTSEngineTests`, `ParsedFeed`, `GitHubRepo`, `.allowsRedirect()`, `ArchiveError`, `Why`, `Strength`, `Failure`, `KeychainDomainStateStore`, `Provenance`, `.speakableText()`, `ExtractedGraph`, `.graphML()`, `DigestController`, `Edge`, `TTSError`, `ArticleSummaryError`, `Phase`, `Scope`, `Answer`?**
  _High betweenness centrality (0.528) - this node is a cross-community bridge._
- **Why does `Foundation` connect `Foundation` to `Project`, `JSONValue`, `ContextAssembler`, `LexicalIndex`, `GitHubAccount`, `ModelContext`, `String`, `KnowledgeStore`, `OllamaClient`, `.check()`, `LLMResponse`, `Retriever`, `ArticleSummary`, `VoiceLoopConfig`, `Plugin.swift`, `Set`, `BYOKLLMKit`, `StrategistRunner`, `.check()`, `BiometricEvaluation`, `ModelContainer`, `LLMProvider`, `VoiceCommandController`, `Handler`, `PINFileSecretStore`, `AppLockCoordinator`, `BiometricService`, `FileCache`, `AppSettings`, `XCTest`, `ReadAloudProfiles`, `Refusal`, `.text()`, `StepProgress`, `GitHubDeviceFlow`, `CatalogEntry`, `FallbackLLM`, `.aggregate()`, `ShimObjectState`, `VectorIndex`, `BYOKFileSecretStore`, `StrategyItemKind`, `PersistentModel`, `.score()`, `SharedInbox`, `LocalLLMEngine`, `.canonicalize()`, `BiometryType`, `SQLiteDatabase`, `TopK`, `.extract()`, `TopK`, `RetrievalKit`, `LLMStreamEvent`, `WireModels.swift`, `IngestError`, `AVFoundation`, `.withLock()`, `PINAttemptResult`, `.body()`, `FetchDescriptor`, `.outcome()`, `LoopbackHTTPServer`, `.analyze()`, `Dependency`, `BiometricLockKit`, `KeychainDomainStateStore`, `Provenance`, `Parent`, `RepoSync.swift`, `GraphViewKitResources`, `StreamDelegate`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Why does `SourceKind` connect `SourceKind` to `Project`, `JSONValue`, `String`, `KnowledgeStore`, `SmartWardEngine`, `.seededEngine()`, `.fetchURL()`, `Sendable`, `SourceKindOption`, `Identifiable`, `SourceFetcher`, `RawItem`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `ModelContext` (e.g. with `.external()` and `.testSecondContextSeesSavedChangesAndEdits()`) actually correct?**
  _`ModelContext` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `unlocked`, `denied`, `AgentRouteKit` to the rest of the system?**
  _698 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Project` be split into smaller, more focused modules?**
  _Cohesion score 0.04719887955182073 - nodes in this community are weakly interconnected._
# REST API Design Proposal

## The Problem

Every action in AssetFlow requires two things:

1. **Which portfolio** — deposit, withdraw, buy, sell, view holdings all happen within a portfolio
2. **Does this user own it** — only the owner can operate on their portfolio

Right now, `userId` and `portfolioId` get passed around everywhere — in URL paths, in request
bodies, in DTOs. It feels redundant because it IS redundant: the portfolio already knows its user.

```
User
 └── Portfolio              ← the aggregate root — everything happens here
      ├── Holdings           (what stocks you hold)
      ├── Transactions       (buy/sell stock)
      └── CashTransactions   (deposit/withdraw cash)
```

## Why userId is Redundant

`Portfolio` has a `@ManyToOne User user` relationship. Given a portfolio ID, you can always get
the user:

```java
Portfolio portfolio = portfolioRepository.findById(portfolioId).orElseThrow();
User owner = portfolio.getUser();  // userId is always derivable
```

Passing `userId` separately creates two sources of truth. The service already proves this —
`CashTransactionService.recordCashTransaction()` ignores `request.userId()` entirely and derives
the user from the portfolio:

```java
// CashTransactionService.java:50
newTransaction.setUser(portfolio.getUser());  // never reads request.userId()
```

## Proposed Endpoint Design

### Principle: Portfolio is the URL root for all operations within it

Since every operation happens inside a portfolio, the portfolio ID goes in the URL path.
The user ID comes from **authorization** (JWT token in the future, service-layer check for now).

### Cash Transactions

```
POST   /portfolios/{portfolioId}/cash-transactions      ← deposit or withdraw
GET    /portfolios/{portfolioId}/cash-transactions      ← list cash transactions
GET    /cash-transactions/{transactionId}               ← single transaction by ID
```

**POST request body** — no userId, no portfolioId (it's already in the URL):
```json
{
  "type": "DEPOSIT",
  "amount": 500.00
}
```

### Stock Transactions

```
POST   /portfolios/{portfolioId}/transactions           ← buy or sell stock
GET    /portfolios/{portfolioId}/transactions            ← list for this portfolio
GET    /portfolios/{portfolioId}/transactions/{ticker}   ← list for specific asset
GET    /transactions/{transactionId}                     ← single by ID
```

### Holdings

```
GET    /portfolios/{portfolioId}/holdings               ← all holdings
GET    /portfolios/{portfolioId}/holdings/{ticker}      ← specific holding
```

### Portfolios

```
GET    /portfolios                                      ← all portfolios for authenticated user
GET    /portfolios/{portfolioId}                        ← single portfolio
POST   /portfolios                                      ← create new portfolio
PATCH  /portfolios/{portfolioId}                        ← update name/currency
```

## How Authorization Works

### Now (no auth)

Until Spring Security is enabled, the service layer checks ownership by loading the portfolio
and verifying the user:

```java
@Transactional
public CashTransactionResponse recordCashTransaction(Long portfolioId,
                                                      CashTransactionRequest request) {
    Portfolio portfolio = portfolioRepository.findByIdForUpdate(portfolioId)
            .orElseThrow(() -> new IllegalStateException("Portfolio not found"));

    // For now: no auth check (no authenticated user to compare against)
    // The portfolio is the only context needed

    // ... deposit/withdraw logic ...
}
```

### Later (with auth)

When Spring Security is added, the authenticated user comes from the security context (JWT token).
The endpoints don't change — only the service layer adds an ownership check:

```java
@Transactional
public CashTransactionResponse recordCashTransaction(Long portfolioId,
                                                      CashTransactionRequest request) {
    Portfolio portfolio = portfolioRepository.findByIdForUpdate(portfolioId)
            .orElseThrow(() -> new IllegalStateException("Portfolio not found"));

    // Auth check: portfolio must belong to the authenticated user
    Long authenticatedUserId = SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal().getId();
    if (!portfolio.getUser().getId().equals(authenticatedUserId)) {
        throw new AccessDeniedException("Not your portfolio");
    }

    // ... same deposit/withdraw logic ...
}
```

The URL stays `POST /portfolios/{portfolioId}/cash-transactions` in both cases.
No `userId` in the URL. No `userId` in the request body. One source of truth.

## What Changes from the Current PR

| Current (PR #5) | Proposed |
|---|---|
| `POST /cash-transactions` with portfolioId + userId in body | `POST /portfolios/{portfolioId}/cash-transactions` with only type + amount in body |
| `GET /cash-transactions/{userId}` | Removed — use `GET /portfolios/{portfolioId}/cash-transactions` instead |
| `GET /cash-transactions/{transactionId}` | `GET /cash-transactions/{transactionId}` (unchanged) |
| `GET /cash-transactions/portfolio/{portfolioId}` | `GET /portfolios/{portfolioId}/cash-transactions` |
| `CashTransaction` entity has `user` FK | Remove — derive from `portfolio.getUser()` |
| `CashTransactionRequest` has userId + portfolioId | Remove both — portfolioId from URL, userId from portfolio |

## What This Fixes

| Problem | How it's resolved |
|---|---|
| Route collision (`/{userId}` vs `/{transactionId}`) | Gone — list endpoints nest under `/portfolios/`, single lookup is `/cash-transactions/{id}` |
| Redundant userId passing | Gone — derived from portfolio or auth context |
| Redundant portfolioId in request body | Gone — it's in the URL path |
| "Deposit endpoint belongs to cash-transaction module but updates portfolio" | Not a problem — URL describes the resource (`cash-transaction`), not the side effects |
| Weird URL (`cash-transaction/portfolios/{id}`) | Reads naturally: `POST /portfolios/42/cash-transactions` = "create a cash transaction in portfolio 42" |

## Note on Java Package vs URL Path

The URL doesn't need to match the Java package. `CashTransactionResource` can live in the
`cash_transaction` package and still serve `/portfolios/{id}/cash-transactions`:

```java
package com.project3.AssetFlow.cash_transaction;

@RestController
@RequiredArgsConstructor
public class CashTransactionResource {

    private final CashTransactionService cashTransactionService;

    @PostMapping("/portfolios/{portfolioId}/cash-transactions")
    public ResponseEntity<CashTransactionResponse> createTransaction(
            @PathVariable Long portfolioId,
            @Valid @RequestBody CashTransactionRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(cashTransactionService.recordCashTransaction(portfolioId, request));
    }

    @GetMapping("/portfolios/{portfolioId}/cash-transactions")
    public ResponseEntity<Page<CashTransactionResponse>> listByPortfolio(
            @PathVariable Long portfolioId,
            @PageableDefault(size = 20, sort = "executedAt",
                             direction = Sort.Direction.DESC) Pageable pageable) {
        return ResponseEntity.ok(
                cashTransactionService.getTransactionsByPortfolio(portfolioId, pageable));
    }

    @GetMapping("/cash-transactions/{transactionId}")
    public ResponseEntity<CashTransactionResponse> getById(
            @PathVariable Long transactionId) {
        return ResponseEntity.ok(
                cashTransactionService.getTransactionById(transactionId));
    }
}
```

Three endpoints. Zero route collisions. No userId anywhere.

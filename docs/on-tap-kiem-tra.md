# Ôn tập kiểm tra — SwiftRide (Design Pattern, Observability, Concurrency)

> Tài liệu ôn tập tổng hợp từ việc đọc source code ngày 29/11/2026. Mọi câu trả lời đều dựa trên code hiện có
> trong repository, kèm đường dẫn file để tự mở ra đối chiếu. Phần "Điểm yếu" là những chỗ nên **chủ động nói**
> khi giảng viên hỏi, thay vì để bị phát hiện.

## Mục lục

1. [Tổng quan hệ thống](#1-tổng-quan-hệ-thống)
2. [Các design pattern đã áp dụng](#2-các-design-pattern-đã-áp-dụng)
3. [Folder Observability có ý nghĩa gì](#3-folder-observability-có-ý-nghĩa-gì)
4. [Tính giá ban đêm (Night pricing)](#4-tính-giá-ban-đêm-night-pricing)
5. [Câu hỏi về matching và concurrency](#5-câu-hỏi-về-matching-và-concurrency)
6. [Bảng tóm tắt concurrency](#6-bảng-tóm-tắt-concurrency)
7. [Danh sách điểm yếu cần biết](#7-danh-sách-điểm-yếu-cần-biết)
8. [Trạng thái test](#8-trạng-thái-test)

---

## 1. Tổng quan hệ thống

- **3 service**: Trip (SQL Server), Matching & Pricing (PostgreSQL schema `matchdb`), Payment (PostgreSQL schema `paydb`).
- **API Gateway** (YARP): JWT, rate limiting, routing. Client không gọi thẳng service.
- Mỗi service có 4 tầng: `Domain` → `Application` → `Infrastructure` → `Api`.
- Giao tiếp: REST đồng bộ (mặc định) hoặc RabbitMQ/MassTransit (event, choreography).
- Hợp đồng event dùng chung: `src/SwiftRide.Contracts/V1/` (record thuần, có hậu tố `V1`).

---

## 2. Các design pattern đã áp dụng

### Bảng tổng hợp

| # | Pattern | Vị trí chính | Đánh giá |
|---|---|---|---|
| 1 | State | `src/TripService/Domain/States/*` | ✅ Đúng, làm tốt nhất |
| 2 | Strategy (pricing) | `src/MatchingService/Domain/IPricingStrategy.cs`, `NightPricingStrategy.cs` | ✅ Đúng |
| 3 | Decorator (các bước tính giá) | `src/MatchingService/Domain/Pricing/` (`IFareComponent`, `BaseFare`, `*Decorator`, `FareCalculator`) | ✅ Đúng (có 1 điểm cần giải thích) |
| 4 | Factory (phương thức thanh toán) | `src/PaymentService/Infrastructure/Gateways/PaymentGatewayFactory.cs` | ⚠️ Thực chất là Registry |
| 5 | Template Method | `MockPaymentGatewayBase` + `MockCardGateway` / `MockWalletGateway` | ⚠️ Có nhưng chưa sạch |
| 6 | Repository + ISP | `TripRepository`, `MatchingRepository`, `PaymentRepository` | ✅ Đúng |
| 7 | Unit of Work | `TripUnitOfWork`, `PaymentUnitOfWork` | ✅ Đúng |
| 8 | Adapter / DIP | `IPaymentClient`, `IMatchingClient` → `PaymentClient`, `MatchingClient` | ✅ Đúng |
| 9 | Transactional Outbox | `TripEventWriter` + `TripOutboxPublisher`, `PaymentEventWriter` + `PaymentOutboxPublisher` | ✅ Trip chuẩn · ⚠️ Payment chưa chuẩn |
| 10 | Idempotent Consumer (Inbox) | `InboxGate`, các `*Consumer` | ✅ Đúng |
| 11 | Pub/Sub + Saga (choreography) + Compensation | `SwiftRide.Contracts/V1`, `PaymentSettledConsumer`, `PaymentCompensationConsumer` | ✅ Đúng hướng · ⚠️ logic sai tầng |
| 12 | Idempotency Key + Double-entry Ledger | `PaymentIdempotency`, `Payment.PostCharge` | ✅ Đúng |
| 13 | Retry + backoff + jitter, Timeout | `RetrySchedule`, `GatewayCallPolicy`, `BoundedMessageRetryPolicy`, HTTP client | ✅ Đúng |
| 14 | API Gateway | `src/ApiGateway` | ✅ |
| 15 | Snapshot / Value Object | `TripSnapshot`, `FareSnapshot`, `Money` | ✅ Đúng |
| 16 | Null Object | `NoOpTripEventWriter`, `NullTripMetrics`, `NullPaymentMetrics` | ✅ Đúng |

### 2.1. State — vòng đời chuyến đi

- `TripState` là lớp trừu tượng; **mọi trigger mặc định ném lỗi** `InvalidTransition`. Mỗi state chỉ override
  các transition hợp lệ của nó.
- `Trip` (context) ủy quyền cho `_state`; setter là `internal` nên bên ngoài Domain không đổi state trực tiếp.
- Terminal: chỉ `Paid`, `Cancelled`, `Failed` có `IsTerminal = true`. `PaymentPending` không terminal.
- `TripStateFactory` dựng lại state từ DB, `Trip.Restore(snapshot)` kiểm tra invariant khi load.

```csharp
// src/TripService/Domain/States/TripState.cs
public virtual void AcceptDriver(Trip trip, string driverId) =>
    throw new TripDomainException("InvalidTransition", $"Cannot accept driver in state {Status}.");

// src/TripService/Domain/States/DriverOfferedState.cs
public override void RejectDriver(Trip trip, string driverId)
{
    ...
    trip.IncrementRejections();
    if (trip.RejectionCount > trip.MaxDriverRejections)   // vượt k → Failed
        trip.TransitionTo(new FailedState());
}
```

**Hỏi:** Tại sao không dùng `switch` trên enum?
**Đáp:** Thêm state mới chỉ cần thêm class (OCP); transition sai bị chặn ngay ở lớp base; mỗi state dễ test riêng
(xem `tests/SwiftRide.TripService.Tests/Domain/InvalidTransitionTests.cs`).

### 2.2. Strategy + Decorator — tính giá

- `IPricingStrategy`: `StandardPricingStrategy`, `NightPricingStrategy`. Đăng ký DI dạng `IEnumerable<IPricingStrategy>`;
  `CreateQuote` chọn theo `Mode`. Thêm mode mới = thêm class + 1 dòng đăng ký.
- `NightPricingStrategy` dùng **composition** (bọc `StandardPricingStrategy`), không kế thừa.
- Decorator theo đúng công thức: `BaseFare → Surge → Toll → Promotion → Tax`; **làm tròn 1 lần ở cuối**.
- Từ commit `3e36be0`, mỗi component nằm ở một file riêng trong folder `src/MatchingService/Domain/Pricing/`
  (`IFareComponent.cs`, `BaseFare.cs`, `SurgeDecorator.cs`, `TollDecorator.cs`, `PromotionDecorator.cs`,
  `TaxDecorator.cs`, `FareCalculator.cs`). Namespace vẫn là `SwiftRide.MatchingService.Domain`, chưa đổi theo tên folder.

```csharp
// src/MatchingService/Domain/Pricing/FareCalculator.cs
IFareComponent fare = new BaseFare(strategy);
fare = new SurgeDecorator(fare);
fare = new TollDecorator(fare);
fare = new PromotionDecorator(fare);
_fare = new TaxDecorator(fare);
```

- LSP: `BaseFare` chặn strategy trả giá âm; `PricingContext.Validate()` kiểm tra `surge>=1`, `0<promo<=1`, `tax>=0`.

**Điểm cần giải thích:** chuỗi decorator được cố định trong constructor `FareCalculator`. Thêm bước mới phải sửa class này.
Lý do: thứ tự là một phần của công thức nghiệp vụ nên cố ý cố định.

### 2.3. Factory + Template Method — Payment

- `PaymentGatewayFactory` nhận `IEnumerable<IPaymentGateway>` từ DI, tra theo `PaymentMethod`.
- **Nên gọi là "Simple Factory dựa trên DI registry"**, vì nó trả instance có sẵn chứ không tạo mới.
- `MockPaymentGatewayBase` là Template Method, nhưng lớp cha lại kiểm tra `method == Wallet/Card` → lớp cha biết
  về lớp con (vi phạm nhẹ OCP). Chấp nhận được vì là mock.

### 2.4. Repository, Unit of Work, DIP

- ISP: `ITripReader`, `ITripWriter`, `ITripUnitOfWork`, `ICommandReceiptStore`, `IActiveAssignmentStore`.
  Matching: `IDriverLocationReader`, `IDriverLocationWriter`, `IQuoteWriter`.
- Entity lưu trữ (`TripRecord`) tách khỏi domain (`Trip`), map qua `TripSnapshot`.
- `IPaymentClient`/`IMatchingClient` ở Application, cài đặt HTTP ở Infrastructure → đổi REST sang event mà không đụng domain.

### 2.5. Outbox, Inbox, Saga

- **Trip**: `TripEventWriter` chỉ thêm record vào `TripDbContext` → event commit **cùng transaction** với thay đổi Trip.
  `TripOutboxPublisher` (BackgroundService) có lease, backoff + jitter, `RequiresAction` khi hết lượt.
- **Inbox**: khóa `(ConsumerName, MessageId)` → chịu được at-least-once.
- **Saga choreography**: `RideCompleted → PaymentSettled/Failed → Trip`; lệch tiền → `PaymentCompensationRequested → Refund → PaymentRefunded`.

### 2.6. Idempotency + Ledger

- Key tất định `trip-{tripId}-payment` + unique index + CHECK trong DB.
- Cùng key + cùng payload → replay; khác payload → 409. Fingerprint dùng SHA-256 của token, **không lưu token gốc**.
- Ghi `Pending` **trước** khi gọi cổng → unique index chọn 1 bên thắng.
- Ledger: `PostCharge` ghi 1 Nợ (rider) + 1 Có (driver), kiểm `IsLedgerBalanced()`; `LedgerEntry` không có hàm sửa (append-only).

---

## 3. Folder Observability có ý nghĩa gì

Folder `Api/Observability/` (có ở cả 3 service và Gateway) giúp **nhìn thấy hệ thống đang làm gì khi chạy**:
request đi qua đâu, mất bao lâu, lỗi ở đâu. Dùng OpenTelemetry.

| File | Vai trò |
|---|---|
| `CorrelationIdMiddleware.cs` | Đọc hoặc tạo header `X-Correlation-Id`, gắn vào log scope, trace, response → 1 mã xuyên suốt Gateway → Trip → Matching → Payment |
| `CorrelationSanitizer.cs` | Chỉ nhận `[a-zA-Z0-9_-.]`, tối đa 128 ký tự; sai thì tạo GUID mới → chống log injection |
| `XxxTelemetry.cs` | Cấu hình tracing (ASP.NET Core, HttpClient, ActivitySource cho Consumer/Outbox, lan truyền `traceparent` qua RabbitMQ) và metrics; export OTLP (`OTEL_EXPORTER_OTLP_ENDPOINT`) hoặc console |
| `TripMetrics.cs` / `PaymentMetrics.cs` | Cài đặt `ITripMetrics` / `IPaymentMetrics` của tầng Application |

Metric nghiệp vụ:

- Trip: `swiftride.trips.created`, `swiftride.trips.completed`, `swiftride.trips.failed` → tỉ lệ chuyến thành công.
- Matching: histogram `MatchingDuration` → thời gian ghép tài xế.
- Payment: `PaymentsSettled`, `PaymentsFailed`, `PaymentsRefunded` → tỉ lệ thanh toán lỗi.

**Hỏi:** Sao lại đặt ở tầng Api?
**Đáp:** Đây là composition root, nơi phụ thuộc framework. Application chỉ biết interface `ITripMetrics` (DIP);
khi không cấu hình thì dùng Null Object `NullTripMetrics`, nên test domain không cần OpenTelemetry.

**Hỏi:** Sao `CorrelationIdMiddleware` lặp lại ở 4 nơi?
**Đáp:** Cố ý: AGENTS.md cấm project `Common`, mỗi service deploy độc lập. Đổi lại phải sửa 4 chỗ khi thay đổi.

---

## 4. Tính giá ban đêm (Night pricing)

- Client gửi `"mode": "night"` trong `POST /trips`. Trip chuyển `Mode` sang Matching (REST `/quote` hoặc `QuoteRequestedV1`).
- `NightPricingStrategy.PrepareContext` nhân `CostPerKm` và `CostPerMinute` với `Matching:NightMultiplier` (mặc định `1.2`).
  Giá trị đã nhân được lưu lại trong quote, nên có thể tính lại đúng giá đã báo.
- Với cấu hình demo (Surge=1, Toll=0, Promotion=1, Tax=0): **giá đêm ≈ giá thường × 1.2** (sai số làm tròn ≤ 2 VND).

```csharp
// src/MatchingService/Domain/NightPricingStrategy.cs
return context with
{
    CostPerKm = context.CostPerKm * _multiplier,
    CostPerMinute = context.CostPerMinute * _multiplier
};
```

Demo bằng Postman: folder **`11 Night pricing - night fare higher than standard`** trong
`postman/SwiftRide.Gateway.Demo.postman_collection.json`. Cùng một tuyến, tạo chuyến `standard` → lấy giá → hủy;
tạo lại chuyến `night` → kiểm tra giá đêm lớn hơn và ≈ × 1.2.

---

## 5. Câu hỏi về matching và concurrency

### Câu 1. Có 10 tài xế ở cùng một vị trí, rider đặt chuyến thì chọn ai?

**Đáp:** Matching lọc tài xế hợp lệ, sắp theo khoảng cách. Nếu **hòa khoảng cách**, chọn người có `DriverId`
nhỏ nhất theo thứ tự chữ cái. Kết quả **tất định**: cùng dữ liệu luôn ra cùng một người.

```csharp
// src/MatchingService/Application/MatchDriver.cs
var candidate = locations
    .Where(d => d.IsOnline                        // đang online
             && d.UpdatedAt >= since              // vị trí còn mới (≤ 300 giây)
             && d.UpdatedAt <= now                // không nhận timestamp ở tương lai
             && !excluded.Contains(d.DriverId))   // loại người đã từ chối / đang bận
    .Select(d => new DriverCandidate(d.DriverId, pickup.DistanceKmTo(d.Position)))
    .Where(d => d.DistanceKm <= options.RadiusKm) // trong bán kính 5 km
    .OrderBy(d => d.DistanceKm)                   // gần nhất trước
    .ThenBy(d => d.DriverId, StringComparer.Ordinal) // hòa → DriverId nhỏ nhất
    .FirstOrDefault();
```

Matching **không biết** tài xế nào đang bận (dữ liệu đó thuộc Trip DB — Database per Service). Trip phải giữ chỗ
tài xế; nếu bận thì thêm vào `excluded` rồi gọi Matching lại:

```csharp
// src/TripService/Application/Trips/TripCommandUseCase.cs — MatchAndOfferDriverAsync
while (!claimedDriver && trip.RejectionCount <= trip.MaxDriverRejections && attempts <= trip.MaxDriverRejections)
{
    attempts++;
    var matchResult = await matchingClient.MatchAsync(new MatchInput(pickup, excludedDrivers.Take(100).ToArray()), ct);
    if (matchResult.Status != MatchStatus.Matched || matchResult.Candidate is null) break;

    var candidateId = matchResult.Candidate.DriverId;
    if (!assignmentStore.TryClaimDriver(candidateId, trip.Id))   // tài xế đang bận
    {
        excludedDrivers.Add(candidateId);                        // loại ra, match lại
        continue;
    }
    trip.OfferReplacementDriver(candidateId);
    ...
}
```

Ví dụ: 10 tài xế `d01…d10` cùng chỗ, đều rảnh → mời `d01`. `d01` từ chối → vào `RejectedDriverIds`, mời `d02`…
Đến lần từ chối thứ 4 (vượt k = 3) → `Failed`.

**Điểm yếu:**
1. Không công bằng khi hòa: `d01` luôn được ưu tiên. Cải tiến: round-robin, ưu tiên người rảnh lâu nhất, rating, random.
2. Vòng lặp chỉ thử tối đa `MaxDriverRejections + 1 = 4` lần. Nếu 4 tài xế đầu theo `DriverId` đều **bận**,
   trip `Failed` dù còn 6 người rảnh. Cải tiến: tách giới hạn "bận" khỏi giới hạn "từ chối", hoặc Matching trả về K ứng viên.
3. Matching đọc tất cả tài xế online rồi lọc trong RAM. Ổn với demo; quy mô lớn nên dùng PostGIS/geohash.

### Câu 2. Hai rider đặt cùng lúc, cùng tài xế gần nhất — có bị gán 1 tài xế cho 2 chuyến không?

**Đáp:** Không. Có 2 lớp:

- Lớp 1 (ứng dụng): `TryClaimDriver` kiểm tra bảng `ActiveDriverAssignments`.
- Lớp 2 (database): nếu hai request cùng qua lớp 1 (race check-then-act), **khóa chính `DriverId`** chỉ cho 1 bên commit.

```csharp
// src/TripService/Infrastructure/Persistence/TripConfiguration.cs
builder.ToTable("ActiveDriverAssignments");
builder.HasKey(a => a.DriverId);              // 1 tài xế ↔ 1 chuyến đang hoạt động
builder.HasIndex(a => a.TripId).IsUnique();   // 1 chuyến ↔ 1 tài xế
```

Bên thua bắt lỗi unique, rollback offer rồi match người khác:

```csharp
try { await unitOfWork.SaveAsync(ct); claimedDriver = true; ... }
catch (Exception ex) when (IsActiveDriverAssignmentConflict(ex))   // SQL 2601 / 2627
{
    assignmentStore.ReleaseDriver(trip.Id);
    excludedDrivers.Add(candidateId);
    trip.WithdrawOffer();
}
```

Test: `tests/SwiftRide.TripService.Tests/Infrastructure/DriverAssignmentRaceTests.cs`
(`TwoTrips_ClaimingSameDriverConcurrently_ExactlyOneWins_...`, `TwoTrips_ConfirmQuoteSameDriverConcurrently_...`).

**Ý chính:** dùng ràng buộc DB chứ không dùng `lock` trong RAM, vì `lock` không có tác dụng khi chạy nhiều instance.

### Câu 3. Rider bấm "Đặt xe" 2 lần (double-click) hoặc gửi 2 request song song?

**Đáp:** 3 lớp:

(a) **Cùng `Idempotency-Key` → replay** (bảng `CommandReceipts`, khóa chính `(Scope, Key)`):

```csharp
// src/TripService/Application/Trips/CreateTripUseCase.cs
var existingReceipt = await receiptStore.FindAsync(scope, cmd.CommandKey, ct);
if (existingReceipt is not null)
{
    if (existingReceipt.RequestHash != requestHash)
        throw new IdempotencyConflictException("Command key reused with different payload."); // 409
    return new CreateTripResult(..., IsReplay: true, ...);   // trả lại chuyến cũ
}
```

(b) **Khác key → bị chặn vì đã có chuyến đang hoạt động:**

```csharp
var activeTrip = await queryReader.GetCurrentAsync(cmd.Actor, ct);
if (activeTrip is not null)
    throw new ActiveTripConflictException(activeTrip.Trip.Id, "Rider already has an active trip."); // 409
...
assignmentStore.ClaimRider(cmd.Actor.Id, trip.Id);
```

(c) **Race thật sự** → bảng `ActiveRiderTrips` có `HasKey(a => a.RiderId)`, DB chỉ cho 1 chuyến commit.
Test: `TripPersistenceTests.ActiveRiderTrip_TwoTripsSameRider_ThrowsUniqueConstraintException`.

Postman folder 01 minh họa: `Replay Create trip`, `Changed create payload conflicts`, `Active trip conflicts`.

### Câu 4. Tài xế bấm Accept đúng lúc rider bấm Cancel?

**Đáp:** Optimistic concurrency bằng `rowversion` của SQL Server.

```csharp
// src/TripService/Infrastructure/Persistence/TripConfiguration.cs
builder.Property(t => t.RowVersion).IsRowVersion();
```

EF Core sinh `UPDATE ... WHERE Id = @id AND RowVersion = @original`. Request commit trước thắng; request sau cập nhật
0 dòng → `DbUpdateConcurrencyException`, thay đổi không được ghi. Trip không bao giờ vừa `Cancelled` vừa `DriverAccepted`.
Test: `TripPersistenceTests.Concurrency_StaleRowVersion_ThrowsDbUpdateConcurrencyException`.

**Vì sao optimistic?** Xung đột trên cùng một chuyến hiếm; không giữ lock qua các lần gọi HTTP; không deadlock.

**Điểm yếu:** `src/TripService/Api/GlobalExceptionHandler.cs` chưa map `DbUpdateConcurrencyException` và lỗi unique
của `ActiveRiderTrips` sang `409`. Client nhận `500` dù dữ liệu vẫn đúng.

### Câu 5. Payment bị gọi 2 lần cùng lúc — có trừ tiền 2 lần không?

**Đáp:** Không, 3 lớp trong `src/PaymentService/Application/Payments/UseCases/ProcessPaymentUseCase.cs`:

```csharp
// 1. Ghi Pending TRƯỚC khi gọi cổng; unique index idempotency_key chọn 1 bên thắng
writer.Add(candidate);
try { await unitOfWork.SaveChangesAsync(ct); }
catch (DuplicateIdempotencyKeyException)
{
    var winner = await reader.GetByIdempotencyKeyAsync(candidate.IdempotencyKey, ct);
    return await ReplayAsync(winner, candidate, ct);     // bên thua chỉ replay
}

// 2. Claim lease nguyên tử: chỉ 1 worker được gọi gateway, tối đa MaxAttempts lần
var claim = await processingStore.TryClaimAsync(payment.Id, ownerId, now, _cfg.Lease, maxAttempts: _cfg.MaxAttempts, ct);
// ClaimStatus.CurrentlyLeased → không gọi cổng

// 3. Fencing khi chốt kết quả: owner đã bị thay thì không được ghi
var completed = await processingStore.CompleteAsync(payment.Id, ownerId, outcomeStr, txCt);
if (!completed) throw new IdempotencyConflictException("Fencing conflict ...");
```

Cổng mock cũng chống trùng theo key (`IMockOperationStore.ExecuteOnceAsync`).
Test: `ProcessPaymentUseCaseTests.ConcurrentDuplicate_ReturnsTheWinnerPayment`,
`PaymentRecoveryTests.ConcurrentRequests_SameKey_OneWinnerAndReplays`,
`RefundRecoveryTests.ConcurrentRefunds_SameKey_OneWinnerAndReplays`.

### Câu 6. Chạy 2 instance service — Outbox publisher / worker có gửi trùng không?

**Đáp:** Mỗi bản ghi được claim bằng lease, `Owner` là concurrency token.

```csharp
// TripConfiguration.cs
builder.Property(j => j.Owner).IsConcurrencyToken();   // TripPaymentJobs
builder.Property(o => o.Owner).IsConcurrencyToken();   // IntegrationOutbox

// TripOutboxPublisher.cs / PaymentOutboxPublisher.cs
candidate.Owner = ownerId;
candidate.LeaseUntilUtc = now.Add(LeaseDuration);
try { await db.SaveChangesAsync(ct); }
catch (DbUpdateConcurrencyException) { return true; }            // instance khác đã claim
...
if (toUpdate is null || toUpdate.Owner != ownerId) return true;  // mất lease → không ghi kết quả
```

Nếu instance chết giữa chừng, lease hết hạn thì instance khác nhận lại → **có thể publish trùng** (at-least-once).
Phía consumer xử lý bằng Inbox (câu 7).
Test: `TripWorkStore_ClaimAndFence_OnlyOneOwnerProcesses`, `TripPaymentJob_FencingInterleaving_*`,
`TripWorkStore_StageCompletion_StaleOwner_DoesNotCompleteJobOfNewOwner`.

### Câu 7. RabbitMQ gửi lại cùng một message?

**Đáp:** Inbox với khóa `(ConsumerName, MessageId)`; message đã xử lý thì bỏ qua. Thêm lớp kiểm tra trạng thái nghiệp vụ.

```csharp
// src/TripService/Infrastructure/Consumers/PaymentSettledConsumer.cs
if (inboxEntry?.ProcessedAtUtc != null) { /* DUPLICATE */ return; }
...
if (ctx.Trip.Status == TripStatus.Paid) { /* đã Paid → chỉ đánh dấu inbox */ }
```

Matching dùng `request.EventId` làm `quoteId`, nên message gửi lại sẽ dùng lại đúng quote cũ (`MatchingRepository.AddAsync`).

### Câu 8. Tài xế gửi vị trí liên tục, request đến sai thứ tự?

**Đáp:** Upsert có điều kiện theo timestamp, một câu SQL nguyên tử. Vị trí cũ đến muộn không ghi đè vị trí mới.

```sql
-- src/MatchingService/Infrastructure/Persistence/MatchingRepository.cs — UpsertAsync
INSERT INTO matchdb.driver_locations (...) VALUES (...)
ON CONFLICT (driver_id) DO UPDATE SET latitude = EXCLUDED.latitude, ...
WHERE driver_locations.updated_at <= EXCLUDED.updated_at
```

---

## 6. Bảng tóm tắt concurrency

| Tình huống | Cơ chế | Nơi đảm bảo |
|---|---|---|
| Nhiều tài xế bằng khoảng cách | `OrderBy(Distance).ThenBy(DriverId)` | Matching |
| 2 chuyến tranh 1 tài xế | `TryClaimDriver` + PK `ActiveDriverAssignments.DriverId` | DB Trip |
| Rider tạo 2 chuyến | Idempotency receipt + PK `ActiveRiderTrips.RiderId` | DB Trip |
| Accept và Cancel cùng lúc | Optimistic concurrency `RowVersion` | DB Trip |
| Charge 2 lần | Unique idempotency key + lease + fencing | DB Payment |
| Nhiều instance worker/outbox | Lease + `Owner` concurrency token | DB mỗi service |
| Message trùng | Inbox `(ConsumerName, MessageId)` + kiểm tra state | Consumer |
| Vị trí đến sai thứ tự | Upsert có `WHERE updated_at <=` | DB Matching |

**Câu chốt:** dự án không dùng `lock`/mutex trong bộ nhớ. Mọi tranh chấp được giải quyết bằng ràng buộc unique,
optimistic concurrency và lease trong DB của chính service đó, nên vẫn đúng khi scale ra nhiều instance.

---

## 7. Danh sách điểm yếu cần biết

| # | Điểm yếu | File | Hướng cải tiến |
|---|---|---|---|
| 1 | Outbox của Payment không cùng transaction với thay đổi Payment (use case commit trước, consumer stage event sau). Phục hồi nhờ Inbox + replay idempotent, nhưng không phải outbox nguyên tử đúng nghĩa | `RideCompletedConsumer.cs` | Stage event trong cùng transaction của use case |
| 2 | Mỗi lần replay sinh `EventId = Guid.NewGuid()` → có thể phát nhiều `PaymentSettledV1` khác EventId (Trip vẫn an toàn nhờ kiểm tra `Paid`) | `RideCompletedConsumer.cs` | EventId tất định (ví dụ dựa trên PaymentId) |
| 3 | Logic nghiệp vụ (chặn settlement muộn, phát hiện lệch tiền, khởi động compensation) nằm trong consumer ở Infrastructure | `PaymentSettledConsumer.cs` | Chuyển vào use case ở Application |
| 4 | `PaymentMethod` không nhận diện được → tự rơi về `Card` | `RideCompletedConsumer.cs` | Trả lỗi permanent |
| 5 | Comment "Payment chỉ INSERT một lần ở trạng thái cuối" sai so với code (INSERT Pending rồi UPDATE) | `src/PaymentService/Domain/Entities/Payment.cs` dòng 9 | Sửa comment |
| 6 | Factory thực chất là Registry; Template Method ở mock gateway để lớp cha biết lớp con | `PaymentGatewayFactory.cs`, `MockPaymentGatewayBase.cs` | Đưa danh sách token alias vào subclass |
| 7 | Chuỗi decorator cố định trong `FareCalculator` | `src/MatchingService/Domain/Pricing/FareCalculator.cs` | Inject danh sách decorator có thứ tự (nếu cần) |
| 8 | Hòa khoảng cách luôn chọn cùng một tài xế; số lần thử bị giới hạn bởi k kể cả khi tài xế chỉ bận | `MatchDriver.cs`, `TripCommandUseCase.cs` | Round-robin / idle time; tách giới hạn "bận" và "từ chối" |
| 9 | Lỗi concurrency (`DbUpdateConcurrencyException`, unique violation rider) trả `500` thay vì `409` | `src/TripService/Api/GlobalExceptionHandler.cs` | Thêm nhánh map sang `409` |

---

## 8. Trạng thái test

Kết quả `dotnet test SwiftRide.sln` chạy ngày 29/11/2026:

| Project test | Kết quả |
|---|---|
| `SwiftRide.TripService.Tests` | 234 pass, 0 fail, 46 skipped |
| `SwiftRide.MatchingService.Tests` | 53 pass, 0 fail, 1 skipped |
| `SwiftRide.Api.Tests` | 112 pass, 0 fail, 6 skipped |
| `SwiftRide.PaymentService.Tests` | ❌ Lỗi biên dịch `CS7036`: constructor `PaymentProcessingStore` cần thêm tham số `PaymentProcessingSettings` (6 chỗ trong `RideCompletedConsumerTests.cs` và `PaymentRecoveryTests.cs`) |

Sau commit `3e36be0` (tách file Pricing), đã chạy lại `SwiftRide.MatchingService.Tests`: 53 pass, 0 fail, 1 skipped.
Commit này không thay đổi Trip và Payment.

Lưu ý:

- Các test race/concurrency ở `tests/SwiftRide.TripService.Tests/Infrastructure/` cần SQL Server thật; có thể nằm trong
  số test bị skip. Nên chạy với DB trước buổi kiểm tra.
- Các test idempotency của Payment chỉ chạy được sau khi sửa lỗi biên dịch ở trên.
- Folder Postman `11 Night pricing` mới được kiểm tra cú pháp script, chưa chạy với backend thật.

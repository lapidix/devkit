---
paths:
  - "**/*_test.go"
---

# What a Go test proves

The stack's testing rule says which code is tested and how it gets its fakes (`rules/go-server/testing.md`, `rules/go-daemon/testing.md`). This file says what each test must prove.

## A test drives a decision

A test sets up a case, runs the code that decides, and checks what the decision produced. Before writing one, name the bug it catches: a wrong branch, a missed rule, a bad conversion. A test with no bug to name is not written.

Why: a test that cannot fail for a wrong decision is run on every change, guards nothing and makes the coverage number lie.

These prove nothing and are not written:

- **An initial, default or constant value read with no action.** `assert.Equal(t, defaultTimeout, NewClient().timeout)` checks that the code uses the constant it uses.
- **A value planted in a fake and read back.** A `fakeUsers` that finds `u`, and a check that the use case returned `u` unchanged: the use case only forwarded it, so the test checks the fake.
- **An expected value taken from the code under test.** `assert.Equal(t, statusLabels[s], Label(s))` passes whatever `statusLabels` holds. The expected value is written out: `"Suspended"`.

A test of the decision gives an input that changes the result:

```go
t.Run("changes nothing for a user who already withdrew", func(t *testing.T) {
	users := &fakeUsers{found: []*domain.User{testkit.User(func(s *domain.UserSnapshot) { s.Status = domain.UserStatusWithdrawn })}}
	revoker := &fakeRevoker{}
	uc := application.NewWithdrawUser(users, revoker, fakeTransaction{}, clock)

	err := uc.Execute(t.Context(), application.WithdrawUserCommand{UserID: "user-1", Reason: domain.WithdrawalReasonMoved})

	require.ErrorIs(t, err, domain.ErrUserAlreadyWithdrawn)
	assert.Empty(t, users.saved)
	assert.Empty(t, revoker.revoked)
})
```

## Calls

A fake records a call only when the call is the outcome: a command sent to another system, such as `Save`, `RevokeAll` or `Send`. The test checks it through `users.saved`. A lookup is never counted; the result built from what it returned is checked.

Why: counting lookups repeats the code line by line, and the test breaks when the code reads the same data another way.

## Assertions

- An assertion names the exact value: `assert.Equal`, `require.ErrorIs`, `assert.Len`. `assert.NotNil` or `assert.NotEmpty` alone does not check a result; its value is checked.
- testifylint, enabled in `rules/go/conventions.md`, rejects the loose and useless testify forms:

| Written | testifylint | Instead |
|---|---|---|
| `assert.True(t, true)`, `assert.Equal(t, n, n)` | `useless-assert` | an assertion on the result |
| `assert.Equal(t, true, ok)` | `bool-compare` | `assert.True(t, ok)` |
| `assert.True(t, n == 3)` | `compares` | `assert.Equal(t, 3, n)` |
| `assert.Equal(t, n, 3)` | `expected-actual` | `assert.Equal(t, 3, n)` |
| `assert.Equal(t, 3, len(xs))` | `len` | `assert.Len(t, xs, 3)` |
| `assert.Nil(t, err)` | `error-nil` | `require.NoError(t, err)` |
| `assert.NoError(t, err)` | `require-error` | `require.NoError(t, err)`: the test cannot go on after an error |

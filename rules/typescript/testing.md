---
paths:
  - "**/*.test.{ts,tsx,mts,cts,js,jsx}"
---

# What a TypeScript test proves

The stack's testing rule says which code is tested and how it gets its fakes (`rules/frontend/testing.md`, `rules/server/testing.md`). This file says what each test must prove.

## A test drives a decision

A test sets up a case, runs the code that decides, and checks what the decision produced. Before writing one, name the bug it catches: a wrong branch, a missed rule, a bad conversion. A test with no bug to name is not written.

Why: a test that cannot fail for a wrong decision is run on every change, guards nothing and makes the coverage number lie.

These prove nothing and are not written:

- **An initial, default or constant value read with no action.** Nothing happens between setup and `expect`, and the expected value is copied from the code:

  ```ts
  it('exposes the validation state as is', () => {
    const { result } = mount();
    expect(result.current.validationState).toEqual({ isValidating: false });
  });
  ```

- **A value planted in a fake and read back.** The fake resolves `{ remainingSeats: 0 }` and the use case returns it unchanged: it only forwarded the value, so the test checks the fake. A value the code converts on the way, such as a DTO mapped to an entity, is a decision and is checked.
- **An expected value taken from the code under test.** `expect(toLabel(status)).toBe(STATUS_LABELS[status])` passes whatever `STATUS_LABELS` holds. The expected value is written out: `toBe('Suspended')`.

A test of the decision gives an input that changes the result:

```ts
it('rejects a user when the organization has no seats left', async () => {
  const organization = { getDetail: vi.fn().mockResolvedValue({ remainingSeats: 0 }) } satisfies Pick<OrganizationAdapter, 'getDetail'>;

  await expect(CreateUserUseCase.execute({ user, organization }, command)).rejects.toThrow(OrganizationSeatLimitExceededError);
});
```

## Calls

A call is asserted only when the call is the outcome: a command sent to another system, such as `revokeAll`, `save` or `send`. A query's call is not asserted; the result built from what it returned is. The exception is an adapter, whose request is its outcome: its test checks the URL each method sends (`rules/frontend/testing.md`).

Why: asserting that a query ran repeats the code line by line, and the test breaks when the code reads the same data another way.

## Assertions

- An assertion names the exact value: `toBe`, `toEqual`, `toStrictEqual`, `rejects.toThrow(ErrorClass)`. `toMatchObject` names the fields this test decides, with their exact values, and leaves the rest to other tests.
- `toBeDefined`, `toBeTruthy`, `toBeFalsy` and `not.toBeUndefined` are not used. Each passes for many wrong values: `toBeTruthy` passes for `'false'`, `1` and `{}`.
- No snapshots: `toMatchSnapshot`, `toMatchInlineSnapshot`, `toMatchFileSnapshot`, `toThrowErrorMatchingSnapshot` and `toThrowErrorMatchingInlineSnapshot`. A snapshot records whatever the code returns, and `vitest -u` accepts a bug as the new expected value.

`check-pr.sh` from the `setting-up-pr-checks` skill blocks these matchers on the lines a pull request adds.

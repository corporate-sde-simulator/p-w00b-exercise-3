# Module 03: SDE Intern KPIs 📊

> KPI = Key Performance Indicator. These are the metrics your manager
> uses to evaluate your work. Know these, and you'll know exactly what
> "good performance" looks like.

---

## The 8 KPIs That Matter

### 1. 🎯 Task Completion Rate
**What it is:** Percentage of assigned tasks you finish per sprint.

| Rating | Completion Rate | What It Means |
|--------|----------------|---------------|
| ⭐ Excellent | 100% | You completed everything assigned |
| ✅ Good | 80-99% | You completed most tasks |
| ⚠️ Needs Work | 60-79% | You're struggling with workload |
| ❌ Concerning | <60% | Your manager will talk to you |

**How to maximize it:**
- Break tasks into smaller steps. Solve one thing at a time.
- If stuck for >1 hour, ask for help. Never sit silently stuck.
- Don't skip the easy tasks to work on the "cool" ones.

---

### 2. 🧪 Test Coverage
**What it is:** Percentage of your code that is tested.

| Rating | Coverage | What It Means |
|--------|----------|---------------|
| ⭐ Excellent | ≥90% | Every path is tested |
| ✅ Good | 75-89% | Most paths are tested |
| ⚠️ Minimum | 60-74% | Acceptable but risky |
| ❌ Bad | <60% | Your PR will be rejected |

**How to maximize it:**
- Write tests BEFORE or WHILE fixing bugs, not just after
- Test both the "happy path" (normal case) and "sad path" (error case)
- Test edge cases: empty inputs, nulls, boundary values

**Example:**
```python
# Happy path
def test_scheduler_processes_task(self):
    scheduler.add(task)
    result = scheduler.run()
    assert result == "completed"

# Sad path
def test_scheduler_handles_empty_queue(self):
    result = scheduler.run()  # No tasks added
    assert result is None      # Should not crash

# Edge case
def test_scheduler_handles_duplicate_ids(self):
    scheduler.add(task_with_id_1)
    scheduler.add(another_task_with_id_1)  # Same ID!
    assert scheduler.count() == 1  # Should handle gracefully
```

---

### 3. 📝 Code Quality
**What it is:** How clean, readable, and maintainable your code is.

**What reviewers look for:**
- ✅ Clear variable names (`user_count` not `uc`)
- ✅ Small functions that do ONE thing
- ✅ Comments explaining WHY (not what)
- ✅ No duplicated code
- ✅ Proper error handling (no bare `except:`)

**What gets rejected:**
- ❌ Functions longer than 30 lines
- ❌ Variables named `x`, `tmp`, `data2`
- ❌ Copy-pasted code blocks
- ❌ `except: pass` (swallowing ALL errors silently)

---

### 4. ⏰ On-Time Delivery
**What it is:** Do you finish before the sprint deadline?

**How it works:**
- Each sprint is typically 1-2 weeks
- Your ticket has a due date → meet it
- If you'll be late, **communicate early** (this alone saves your rating)

**The golden rule:**
> "Bad news early is good news. Bad news late is a career problem."

If you're going to miss a deadline, tell your manager 2 days before,
not 2 hours before.

---

### 5. 🔄 PR Quality
**What it is:** How good are your Pull Requests?

**A good PR has:**
- ✅ Clear title linking to the ticket: `Fix PLATFORM-2835: Rate limiter window calculation`
- ✅ Description explaining WHAT changed and WHY
- ✅ Small, focused changes (not 500 files changed)
- ✅ Tests included
- ✅ No unrelated changes mixed in

**A bad PR has:**
- ❌ Title: "Fixed stuff"
- ❌ No description
- ❌ 20 files changed across 5 different features
- ❌ No tests
- ❌ Debug `console.log()` statements left in

---

### 6. 💬 Communication
**What it is:** How well you keep your team informed.

**What good communication looks like:**
- Daily standup: "Yesterday I fixed the rate limiter bug. Today I'll write tests. No blockers."
- When stuck: "I've been stuck on the threading issue for an hour. I've tried X and Y. Can someone point me in the right direction?"
- When delayed: "I won't finish Task-5 by Friday. The connection pool bug is more complex than estimated. I'll need until Monday."

**What bad communication looks like:**
- Radio silence for 3 days
- "I'm stuck" (without explaining what you've tried)
- Asking for help without doing any research first

---

### 7. 🐛 Bug Introduction Rate
**What it is:** Do your fixes introduce NEW bugs?

**How to keep this low:**
- Run ALL tests after EVERY change, not just the test for your fix
- Don't change code you don't understand — read it first
- Make the smallest change possible to fix the bug

**The #1 rule:**
> "If you don't understand why the existing code is wrong,
> you definitely don't understand why your fix is right."

---

### 8. 📚 Learning Velocity
**What it is:** How quickly do you learn new concepts and improve?

**What managers track:**
- Week 1: You needed help on every task
- Week 4: You're solving similar tasks independently
- Week 8: You're helping OTHER interns

**How to improve:**
- After fixing a bug, understand WHY it was a bug (not just HOW to fix it)
- Keep notes on patterns you see repeatedly
- Ask "why is it designed this way?" not just "what does this do?"

---

## KPI Summary Scorecard

Here's what "excellent intern" vs "struggling intern" looks like:

| KPI | Excellent Intern | Struggling Intern |
|-----|-----------------|-------------------|
| Task Completion | 100% of sprint tasks | <60% completed |
| Test Coverage | 90%+ with edge cases | No tests added |
| Code Quality | Clean, readable, small functions | Long, messy, copy-pasted |
| On-Time Delivery | Always on time or communicates early | Misses deadlines silently |
| PR Quality | Clear title, description, focused | "Fixed stuff", 500 file changes |
| Communication | Proactive updates, asks smart questions | Radio silence or "I'm stuck" |
| Bug Introduction | Zero new bugs from fixes | Fixes one bug, creates two |
| Learning Velocity | Independent by Week 4 | Still asking same questions at Week 6 |

---

## The One Thing That Matters Most

If you remember nothing else from this module, remember this:

> **"Communicate early, communicate often."**

Your manager would rather hear "I'm stuck and need help" on Monday
than "I couldn't finish it" on Friday.

No intern has ever been fired for asking too many questions.
Many interns have been rated poorly for staying silent when stuck.

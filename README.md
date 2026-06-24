import { useState, useEffect, useCallback } from "react";

// ─── Theme ───────────────────────────────────────────────────────────────────
const T = {
  sage: "#4A7C6F",
  sageMid: "#A8D5C9",
  sageLight: "#E8F5F1",
  lavender: "#7B6FA8",
  lavLight: "#F0EEF8",
  amber: "#C4853A",
  amberLight: "#FFF3E6",
  rose: "#B55B6E",
  roseLight: "#FBF0F2",
  ink: "#1C2B2B",
  ink2: "#3A4A4A",
  muted: "#7A8C8C",
  surface: "#FFFFFF",
  bg: "#F4F7F6",
  border: "#E0E9E7",
  blue: "#4A7AB5",
  blueLight: "#EBF4FF",
};

const categoryMeta = {
  Mindfulness: { icon: "🧘", bg: T.sageLight, color: T.sage },
  Fitness:     { icon: "🏃", bg: T.amberLight, color: T.amber },
  Learning:    { icon: "📚", bg: T.lavLight, color: T.lavender },
  Sleep:       { icon: "💤", bg: "#EDF2FF", color: "#5C7CFA" },
  Nutrition:   { icon: "🥗", bg: "#F0FFF4", color: "#38A169" },
  Wellness:    { icon: "🌿", bg: T.sageLight, color: T.sage },
  Hydration:   { icon: "💧", bg: T.blueLight, color: T.blue },
  Creativity:  { icon: "✍️", bg: T.roseLight, color: T.rose },
};

// ─── Seed Data ────────────────────────────────────────────────────────────────
const seedHabits = [
  { id: 1, name: "Morning meditation", category: "Mindfulness", freq: "Daily", time: "07:00", streak: 14, best: 31, why: "Ground myself before the day starts.", completions: {}, active: true },
  { id: 2, name: "Drink 8 glasses of water", category: "Hydration", freq: "Daily", time: "All day", streak: 9, best: 22, why: "Stay energized throughout the day.", completions: {}, active: true },
  { id: 3, name: "30 min walk", category: "Fitness", freq: "Daily", time: "08:30", streak: 7, best: 19, why: "Clear my head and move my body.", completions: {}, active: true },
  { id: 4, name: "Read 20 pages", category: "Learning", freq: "Daily", time: "21:00", streak: 22, best: 45, why: "Grow a little smarter every evening.", completions: {}, active: true },
  { id: 5, name: "Journaling", category: "Mindfulness", freq: "Daily", time: "21:30", streak: 5, best: 13, why: "Process thoughts before bed.", completions: {}, active: true },
  { id: 6, name: "Evening stretch", category: "Fitness", freq: "Weekdays", time: "21:00", streak: 3, best: 8, why: "Sleep better, recover faster.", completions: {}, active: true },
];

const todayKey = () => new Date().toISOString().split("T")[0];

const weekDays = [
  { d: "M", v: 100 }, { d: "T", v: 83 }, { d: "W", v: 67 },
  { d: "T", v: 100 }, { d: "F", v: 33 }, { d: "S", v: 50 }, { d: "S", v: 65 },
];

const achievements = [
  { icon: "🏅", name: "First Step", desc: "Completed your first habit", earned: true },
  { icon: "🔥", name: "On Fire", desc: "7-day streak", earned: true },
  { icon: "💎", name: "Diamond Mind", desc: "30-day streak", earned: false },
  { icon: "🌟", name: "Overachiever", desc: "100% completion for a week", earned: false },
  { icon: "🧘", name: "Zen Master", desc: "30 meditations", earned: true },
  { icon: "📚", name: "Bookworm", desc: "Read 500 pages total", earned: false },
];

// ─── Shared Components ────────────────────────────────────────────────────────
const Toast = ({ msg, visible }) => (
  <div style={{
    position: "fixed", bottom: 100, left: "50%", transform: "translateX(-50%)",
    background: T.ink, color: "#fff", padding: "10px 22px", borderRadius: 24,
    fontSize: 13, fontWeight: 500, whiteSpace: "nowrap", zIndex: 999,
    opacity: visible ? 1 : 0, transition: "opacity 0.3s", pointerEvents: "none",
    boxShadow: "0 4px 20px rgba(28,43,43,0.3)",
  }}>{msg}</div>
);

const ProgressRing = ({ pct, size = 90, stroke = 8, color = T.sageMid }) => {
  const r = (size - stroke) / 2;
  const circ = 2 * Math.PI * r;
  const offset = circ - (pct / 100) * circ;
  return (
    <svg width={size} height={size} viewBox={`0 0 ${size} ${size}`}>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke="rgba(255,255,255,0.1)" strokeWidth={stroke}/>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={color} strokeWidth={stroke}
        strokeDasharray={circ} strokeDashoffset={offset} strokeLinecap="round"
        transform={`rotate(-90 ${size/2} ${size/2})`} style={{ transition: "stroke-dashoffset 0.5s ease" }}/>
    </svg>
  );
};

const MiniBar = ({ pct, color }) => (
  <div style={{ height: 4, background: T.border, borderRadius: 2, marginTop: 6 }}>
    <div style={{ height: 4, width: `${pct}%`, background: color, borderRadius: 2, transition: "width 0.4s" }}/>
  </div>
);

const Chip = ({ label, active, onClick }) => (
  <button onClick={onClick} style={{
    padding: "6px 14px", borderRadius: 20, fontSize: 12, fontWeight: 500,
    border: `1px solid ${active ? T.sage : T.border}`,
    background: active ? T.sage : T.surface, color: active ? "#fff" : T.muted,
    cursor: "pointer", whiteSpace: "nowrap", flexShrink: 0, transition: "all 0.12s",
  }}>{label}</button>
);

const BackBtn = ({ onClick }) => (
  <button onClick={onClick} style={{
    width: 36, height: 36, borderRadius: 10, background: T.bg, border: "none",
    display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer",
    fontSize: 18, color: T.ink2, flexShrink: 0,
  }}>←</button>
);

const StatCard = ({ label, value, delta, deltaUp, accent }) => (
  <div style={{
    background: T.surface, border: `1px solid ${T.border}`, borderRadius: 12, padding: "14px 14px",
    flex: 1,
  }}>
    <div style={{ fontSize: 11, color: T.muted, fontWeight: 500, marginBottom: 6 }}>{label}</div>
    <div style={{ fontSize: 22, fontWeight: 700, color: T.ink, lineHeight: 1 }}>{value}</div>
    {delta && (
      <div style={{ fontSize: 11, fontWeight: 500, color: deltaUp ? T.sage : T.amber, marginTop: 4 }}>
        {deltaUp ? "↑" : "→"} {delta}
      </div>
    )}
  </div>
);

// ─── HOME SCREEN ──────────────────────────────────────────────────────────────
function HomeScreen({ habits, setHabits, showToast }) {
  const [filter, setFilter] = useState("All");
  const today = todayKey();

  const doneCount = habits.filter(h => h.completions[today]).length;
  const pct = habits.length ? Math.round((doneCount / habits.length) * 100) : 0;

  const toggle = (id) => {
    setHabits(prev => prev.map(h => {
      if (h.id !== id) return h;
      const wasDone = !!h.completions[today];
      const newCompletions = { ...h.completions };
      if (wasDone) { delete newCompletions[today]; }
      else { newCompletions[today] = true; }
      showToast(wasDone ? "Habit unmarked" : "✓ Habit complete!");
      return { ...h, completions: newCompletions, streak: wasDone ? Math.max(0, h.streak - 1) : h.streak + 1 };
    }));
  };

  const categories = ["All", ...new Set(habits.map(h => h.category))];
  const visible = filter === "All" ? habits : habits.filter(h => h.category === filter);
  const totalStreak = habits.reduce((s, h) => s + h.streak, 0);

  return (
    <div style={{ display: "flex", flexDirection: "column", flex: 1 }}>
      {/* Header */}
      <div style={{ padding: "16px 16px 8px" }}>
        <div style={{ fontSize: 13, color: T.muted, marginBottom: 2 }}>Good morning ✦</div>
        <div style={{ fontSize: 24, fontWeight: 700, color: T.ink, letterSpacing: -0.4 }}>Your Habits</div>
      </div>

      {/* Progress Ring Card */}
      <div style={{ padding: "10px 16px" }}>
        <div style={{
          background: `linear-gradient(145deg, #2A4A42, ${T.ink})`,
          borderRadius: 24, padding: 20, display: "flex", alignItems: "center", gap: 20,
        }}>
          <div style={{ position: "relative", flexShrink: 0 }}>
            <ProgressRing pct={pct} />
            <div style={{
              position: "absolute", inset: 0, display: "flex", alignItems: "center",
              justifyContent: "center", flexDirection: "column",
            }}>
              <span style={{ fontSize: 18, fontWeight: 700, color: "#fff" }}>{pct}%</span>
            </div>
          </div>
          <div style={{ flex: 1 }}>
            <div style={{ fontSize: 10, color: "rgba(255,255,255,0.5)", fontWeight: 600, letterSpacing: 0.5, textTransform: "uppercase", marginBottom: 4 }}>Today's progress</div>
            <div style={{ fontSize: 20, fontWeight: 700, color: "#fff", marginBottom: 6 }}>
              {doneCount} of {habits.length} done
            </div>
            <div style={{ display: "flex", gap: 6, flexWrap: "wrap" }}>
              {["Morning", "Fitness", "Evening"].map(tag => (
                <span key={tag} style={{
                  background: tag === "Morning" || tag === "Fitness" ? T.sage : "rgba(255,255,255,0.12)",
                  color: tag === "Evening" ? "rgba(255,255,255,0.7)" : "#fff",
                  borderRadius: 20, padding: "3px 10px", fontSize: 11, fontWeight: 500,
                }}>{tag}</span>
              ))}
            </div>
          </div>
        </div>
      </div>

      {/* Streak Row */}
      <div style={{ padding: "4px 16px 8px" }}>
        <div style={{ display: "flex", gap: 8 }}>
          {[
            { icon: "🔥", val: habits[0]?.streak ?? 14, lbl: "Day streak", bg: T.amberLight },
            { icon: "🏆", val: Math.max(...habits.map(h => h.best)), lbl: "Best streak", bg: T.sageLight, isEmoji: false },
            { icon: "✓", val: totalStreak, lbl: "Total done", bg: T.lavLight, isEmoji: false },
          ].map(({ icon, val, lbl, bg, isEmoji }) => (
            <div key={lbl} style={{
              flex: 1, background: T.surface, border: `1px solid ${T.border}`, borderRadius: 12,
              padding: "12px 10px", display: "flex", alignItems: "center", gap: 8,
            }}>
              <div style={{ width: 34, height: 34, borderRadius: 10, background: bg, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16, flexShrink: 0 }}>{icon}</div>
              <div>
                <div style={{ fontSize: 17, fontWeight: 700, color: T.ink }}>{val}</div>
                <div style={{ fontSize: 10, color: T.muted, marginTop: 1 }}>{lbl}</div>
              </div>
            </div>
          ))}
        </div>
      </div>

      {/* Section header */}
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "8px 16px 4px" }}>
        <span style={{ fontSize: 15, fontWeight: 700, color: T.ink }}>Today's list</span>
        <span style={{ fontSize: 12, color: T.muted }}>{new Date().toLocaleDateString("en-US", { weekday: "long", month: "short", day: "numeric" })}</span>
      </div>

      {/* Filter chips */}
      <div style={{ display: "flex", gap: 8, padding: "0 16px 10px", overflowX: "auto", scrollbarWidth: "none" }}>
        {categories.map(c => (
          <Chip key={c} label={c} active={filter === c} onClick={() => setFilter(c)} />
        ))}
      </div>

      {/* Habit list */}
      <div style={{ flex: 1, overflowY: "auto", padding: "0 16px 16px", scrollbarWidth: "none" }}>
        {visible.map(h => {
          const done = !!h.completions[today];
          const meta = categoryMeta[h.category] || { icon: "⭐", bg: T.bg, color: T.muted };
          return (
            <div key={h.id} style={{
              background: done ? T.sageLight : T.surface,
              border: `1px solid ${done ? T.sageMid : T.border}`,
              borderRadius: 16, padding: "14px", marginBottom: 10,
              display: "flex", alignItems: "center", gap: 12, cursor: "pointer",
              transition: "all 0.15s",
            }}>
              <div style={{ width: 44, height: 44, borderRadius: 14, background: meta.bg, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22, flexShrink: 0 }}>
                {meta.icon}
              </div>
              <div style={{ flex: 1, minWidth: 0 }}>
                <div style={{ fontSize: 15, fontWeight: 600, color: T.ink, marginBottom: 3 }}>{h.name}</div>
                <div style={{ fontSize: 12, color: T.muted, display: "flex", alignItems: "center", gap: 6 }}>
                  <span>{h.time} · {h.category}</span>
                  <span>·</span>
                  <span style={{ fontWeight: 600, color: T.amber }}>🔥 {h.streak}</span>
                </div>
              </div>
              <button onClick={() => toggle(h.id)} style={{
                width: 34, height: 34, borderRadius: "50%", border: `2px solid ${done ? T.sage : T.border}`,
                background: done ? T.sage : "transparent", cursor: "pointer", flexShrink: 0,
                display: "flex", alignItems: "center", justifyContent: "center",
                fontSize: 16, color: done ? "#fff" : T.muted, transition: "all 0.15s",
              }}>{done ? "✓" : "○"}</button>
            </div>
          );
        })}
        {visible.length === 0 && (
          <div style={{ textAlign: "center", padding: "40px 20px", color: T.muted }}>
            <div style={{ fontSize: 40, marginBottom: 12 }}>🌱</div>
            <div style={{ fontSize: 16, fontWeight: 600, color: T.ink, marginBottom: 6 }}>No habits here yet</div>
            <div style={{ fontSize: 13 }}>Add your first habit to get started.</div>
          </div>
        )}
      </div>
    </div>
  );
}

// ─── STATS SCREEN ─────────────────────────────────────────────────────────────
function StatsScreen({ habits }) {
  const today = todayKey();
  const scoreData = habits.map(h => {
    const meta = categoryMeta[h.category] || { icon: "⭐", bg: T.bg, color: T.sage };
    const pct = Math.min(100, Math.round((h.streak / 30) * 100));
    return { ...h, pct, meta };
  }).sort((a, b) => b.pct - a.pct);

  return (
    <div style={{ flex: 1, overflowY: "auto", scrollbarWidth: "none" }}>
      {/* Header */}
      <div style={{ padding: "16px 16px 8px" }}>
        <div style={{ fontSize: 13, color: T.muted, marginBottom: 2 }}>Weekly overview</div>
        <div style={{ fontSize: 24, fontWeight: 700, color: T.ink, letterSpacing: -0.4 }}>Statistics</div>
      </div>

      {/* Week Bar Chart */}
      <div style={{ margin: "0 16px 16px", background: T.lavLight, borderRadius: 20, padding: 20 }}>
        <div style={{ fontSize: 12, color: T.lavender, fontWeight: 600, marginBottom: 14 }}>Completion rate · This week</div>
        <div style={{ display: "flex", gap: 6, justifyContent: "space-between" }}>
          {weekDays.map((w, i) => (
            <div key={i} style={{ display: "flex", flexDirection: "column", alignItems: "center", gap: 4, flex: 1 }}>
              <div style={{ fontSize: 10, color: T.lavender, fontWeight: 600 }}>{w.v}%</div>
              <div style={{ height: 64, display: "flex", alignItems: "flex-end" }}>
                <div style={{
                  width: "100%", minWidth: 18, borderRadius: "4px 4px 0 0",
                  height: Math.round(w.v * 0.6), minHeight: 4,
                  background: w.v >= 80 ? T.lavender : w.v >= 50 ? "#B8AEDE" : "#D8D3F0",
                  transition: "height 0.4s",
                }}/>
              </div>
              <div style={{ fontSize: 10, color: T.muted, fontWeight: 500 }}>{w.d}</div>
            </div>
          ))}
        </div>
      </div>

      {/* Stats Grid */}
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10, padding: "0 16px 16px" }}>
        <StatCard label="Avg. daily" value="4.2" delta="+0.8 vs last week" deltaUp />
        <StatCard label="Completion" value="71%" delta="+6% this month" deltaUp />
        <StatCard label="Best day" value="Mon" delta="6 of 6 done" deltaUp />
        <StatCard label="Needs work" value="Fri" delta="2 of 6 done" deltaUp={false} />
      </div>

      {/* Monthly Heatmap preview */}
      <div style={{ margin: "0 16px 16px", background: T.surface, border: `1px solid ${T.border}`, borderRadius: 16, padding: 16 }}>
        <div style={{ fontSize: 14, fontWeight: 700, color: T.ink, marginBottom: 12 }}>Monthly activity</div>
        <div style={{ display: "flex", gap: 3, flexWrap: "wrap" }}>
          {Array.from({ length: 30 }, (_, i) => {
            const intensity = Math.random();
            const bg = intensity > 0.7 ? T.sage : intensity > 0.4 ? T.sageMid : intensity > 0.15 ? T.sageLight : T.bg;
            return <div key={i} style={{ width: 18, height: 18, borderRadius: 4, background: bg, border: `1px solid ${T.border}` }} />;
          })}
        </div>
        <div style={{ display: "flex", alignItems: "center", gap: 8, marginTop: 10 }}>
          <span style={{ fontSize: 11, color: T.muted }}>Less</span>
          {[T.bg, T.sageLight, T.sageMid, T.sage].map((c, i) => (
            <div key={i} style={{ width: 14, height: 14, borderRadius: 3, background: c, border: `1px solid ${T.border}` }}/>
          ))}
          <span style={{ fontSize: 11, color: T.muted }}>More</span>
        </div>
      </div>

      {/* Habit Performance */}
      <div style={{ padding: "0 16px", marginBottom: 4 }}>
        <div style={{ fontSize: 14, fontWeight: 700, color: T.ink, marginBottom: 10 }}>Habit performance</div>
        {scoreData.map(h => (
          <div key={h.id} style={{
            background: T.surface, border: `1px solid ${T.border}`, borderRadius: 12,
            padding: "12px 14px", marginBottom: 8, display: "flex", alignItems: "center", gap: 10,
          }}>
            <div style={{ width: 32, height: 32, borderRadius: 8, background: h.meta.bg, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16, flexShrink: 0 }}>
              {h.meta.icon}
            </div>
            <div style={{ flex: 1, minWidth: 0 }}>
              <div style={{ fontSize: 13, fontWeight: 600, color: T.ink }}>{h.name}</div>
              <MiniBar pct={h.pct} color={h.meta.color} />
            </div>
            <div style={{ fontSize: 12, fontWeight: 700, color: T.muted, minWidth: 34, textAlign: "right" }}>{h.pct}%</div>
          </div>
        ))}
      </div>

      <div style={{ height: 20 }} />
    </div>
  );
}

// ─── ADD HABIT SCREEN ─────────────────────────────────────────────────────────
function AddHabitScreen({ onBack, onSave, editHabit }) {
  const [form, setForm] = useState(editHabit || {
    name: "", why: "", category: "Mindfulness", freq: "Daily", time: "07:00",
  });
  const [errors, setErrors] = useState({});

  const cats = Object.keys(categoryMeta);
  const freqs = ["Daily", "Weekdays", "Weekly"];

  const validate = () => {
    const e = {};
    if (!form.name.trim()) e.name = "Name required";
    setErrors(e);
    return !Object.keys(e).length;
  };

  const submit = () => {
    if (!validate()) return;
    onSave(form);
  };

  const field = (key, val) => setForm(p => ({ ...p, [key]: val }));

  return (
    <div style={{ display: "flex", flexDirection: "column", flex: 1 }}>
      <div style={{
        padding: "14px 16px", display: "flex", alignItems: "center", gap: 12,
        borderBottom: `1px solid ${T.border}`, flexShrink: 0,
      }}>
        <BackBtn onClick={onBack} />
        <span style={{ fontSize: 17, fontWeight: 700, color: T.ink }}>{editHabit ? "Edit habit" : "New habit"}</span>
      </div>

      <div style={{ flex: 1, overflowY: "auto", scrollbarWidth: "none" }}>
        <div style={{ padding: "16px 16px 0" }}>
          {/* Name */}
          <div style={{ fontSize: 11, fontWeight: 600, color: T.muted, letterSpacing: 0.4, textTransform: "uppercase", marginBottom: 6 }}>Habit name</div>
          <input value={form.name} onChange={e => field("name", e.target.value)}
            placeholder="e.g. Morning run"
            style={{
              width: "100%", border: `1.5px solid ${errors.name ? "#e53e3e" : T.border}`, borderRadius: 12,
              padding: "12px 14px", fontSize: 15, color: T.ink, background: T.surface, outline: "none",
              marginBottom: errors.name ? 4 : 16, fontFamily: "inherit", boxSizing: "border-box",
            }} />
          {errors.name && <div style={{ fontSize: 12, color: "#e53e3e", marginBottom: 12 }}>{errors.name}</div>}

          {/* Why */}
          <div style={{ fontSize: 11, fontWeight: 600, color: T.muted, letterSpacing: 0.4, textTransform: "uppercase", marginBottom: 6 }}>Why this habit?</div>
          <textarea value={form.why} onChange={e => field("why", e.target.value)}
            placeholder="I want to feel energized every morning…"
            style={{
              width: "100%", border: `1.5px solid ${T.border}`, borderRadius: 12,
              padding: "12px 14px", fontSize: 15, color: T.ink, background: T.surface,
              outline: "none", marginBottom: 16, fontFamily: "inherit", height: 80, resize: "none", boxSizing: "border-box",
            }} />

          {/* Category */}
          <div style={{ fontSize: 11, fontWeight: 600, color: T.muted, letterSpacing: 0.4, textTransform: "uppercase", marginBottom: 8 }}>Category</div>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8, marginBottom: 16 }}>
            {cats.map(c => {
              const meta = categoryMeta[c];
              const sel = form.category === c;
              return (
                <button key={c} onClick={() => field("category", c)} style={{
                  border: `1.5px solid ${sel ? T.sage : T.border}`, borderRadius: 12,
                  padding: "10px 12px", display: "flex", alignItems: "center", gap: 8,
                  cursor: "pointer", background: sel ? T.sageLight : T.surface, transition: "all 0.12s",
                  fontFamily: "inherit",
                }}>
                  <span style={{ fontSize: 20 }}>{meta.icon}</span>
                  <span style={{ fontSize: 13, fontWeight: 500, color: sel ? T.sage : T.ink }}>{c}</span>
                </button>
              );
            })}
          </div>

          {/* Frequency */}
          <div style={{ fontSize: 11, fontWeight: 600, color: T.muted, letterSpacing: 0.4, textTransform: "uppercase", marginBottom: 8 }}>Frequency</div>
          <div style={{ display: "flex", gap: 8, marginBottom: 16 }}>
            {freqs.map(f => (
              <button key={f} onClick={() => field("freq", f)} style={{
                flex: 1, border: `1.5px solid ${form.freq === f ? T.sage : T.border}`, borderRadius: 12,
                padding: "10px 0", textAlign: "center", fontSize: 13, fontWeight: 500,
                color: form.freq === f ? "#fff" : T.muted, background: form.freq === f ? T.sage : T.surface,
                cursor: "pointer", transition: "all 0.12s", fontFamily: "inherit",
              }}>{f}</button>
            ))}
          </div>

          {/* Time */}
          <div style={{ fontSize: 11, fontWeight: 600, color: T.muted, letterSpacing: 0.4, textTransform: "uppercase", marginBottom: 6 }}>Reminder time</div>
          <input type="time" value={form.time} onChange={e => field("time", e.target.value)}
            style={{
              width: "100%", border: `1.5px solid ${T.border}`, borderRadius: 12,
              padding: "12px 14px", fontSize: 15, color: T.ink, background: T.surface,
              outline: "none", marginBottom: 20, fontFamily: "inherit", boxSizing: "border-box",
            }} />
        </div>

        <div style={{ padding: "0 16px 24px" }}>
          <button onClick={submit} style={{
            width: "100%", background: T.sage, color: "#fff", border: "none",
            borderRadius: 14, padding: "15px 0", fontSize: 16, fontWeight: 600,
            cursor: "pointer", fontFamily: "inherit", letterSpacing: 0.2,
          }}>{editHabit ? "Save changes" : "Create habit"}</button>
        </div>
      </div>
    </div>
  );
}

// ─── HABIT DETAIL SCREEN ──────────────────────────────────────────────────────
function HabitDetailScreen({ habit, onBack, onEdit, onDelete }) {
  const meta = categoryMeta[habit.category] || { icon: "⭐", bg: T.bg, color: T.sage };
  const pct = Math.min(100, Math.round((habit.streak / 30) * 100));

  return (
    <div style={{ display: "flex", flexDirection: "column", flex: 1 }}>
      <div style={{
        padding: "14px 16px", display: "flex", alignItems: "center", gap: 12,
        borderBottom: `1px solid ${T.border}`, flexShrink: 0,
      }}>
        <BackBtn onClick={onBack} />
        <span style={{ fontSize: 17, fontWeight: 700, color: T.ink, flex: 1 }}>Habit detail</span>
        <button onClick={onEdit} style={{ fontSize: 13, color: T.sage, fontWeight: 600, background: "none", border: "none", cursor: "pointer", fontFamily: "inherit" }}>Edit</button>
      </div>

      <div style={{ flex: 1, overflowY: "auto", padding: "16px 16px", scrollbarWidth: "none" }}>
        {/* Hero card */}
        <div style={{
          background: `linear-gradient(145deg, #2A4A42, ${T.ink})`, borderRadius: 24,
          padding: 24, marginBottom: 16, display: "flex", alignItems: "center", gap: 16,
        }}>
          <div style={{ width: 60, height: 60, borderRadius: 18, background: "rgba(255,255,255,0.12)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 28, flexShrink: 0 }}>
            {meta.icon}
          </div>
          <div style={{ flex: 1 }}>
            <div style={{ fontSize: 20, fontWeight: 700, color: "#fff", marginBottom: 4 }}>{habit.name}</div>
            <div style={{ fontSize: 13, color: "rgba(255,255,255,0.6)", marginBottom: 10 }}>{habit.category} · {habit.freq}</div>
            {habit.why && <div style={{ fontSize: 12, color: "rgba(255,255,255,0.5)", fontStyle: "italic" }}>"{habit.why}"</div>}
          </div>
        </div>

        {/* Stats row */}
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10, marginBottom: 16 }}>
          <div style={{ background: T.amberLight, borderRadius: 14, padding: 16, textAlign: "center" }}>
            <div style={{ fontSize: 32, fontWeight: 800, color: T.amber }}>{habit.streak}</div>
            <div style={{ fontSize: 12, color: T.amber, fontWeight: 600 }}>🔥 Current streak</div>
          </div>
          <div style={{ background: T.sageLight, borderRadius: 14, padding: 16, textAlign: "center" }}>
            <div style={{ fontSize: 32, fontWeight: 800, color: T.sage }}>{habit.best}</div>
            <div style={{ fontSize: 12, color: T.sage, fontWeight: 600 }}>🏅 Best streak</div>
          </div>
        </div>

        {/* Progress */}
        <div style={{ background: T.surface, border: `1px solid ${T.border}`, borderRadius: 16, padding: 16, marginBottom: 16 }}>
          <div style={{ fontSize: 13, fontWeight: 700, color: T.ink, marginBottom: 10 }}>Monthly progress</div>
          <div style={{ display: "flex", alignItems: "center", gap: 14 }}>
            <div style={{ position: "relative", flexShrink: 0 }}>
              <ProgressRing pct={pct} size={70} stroke={7} color={meta.color} />
              <div style={{ position: "absolute", inset: 0, display: "flex", alignItems: "center", justifyContent: "center" }}>
                <span style={{ fontSize: 14, fontWeight: 700, color: T.ink }}>{pct}%</span>
              </div>
            </div>
            <div>
              <div style={{ fontSize: 15, fontWeight: 600, color: T.ink, marginBottom: 4 }}>{pct}% this month</div>
              <div style={{ fontSize: 12, color: T.muted }}>Goal: 30-day streak</div>
              <div style={{ fontSize: 12, color: T.muted, marginTop: 2 }}>{30 - habit.streak > 0 ? `${30 - habit.streak} days to go` : "🎉 Goal reached!"}</div>
            </div>
          </div>
        </div>

        {/* Details */}
        <div style={{ background: T.surface, border: `1px solid ${T.border}`, borderRadius: 16, padding: 16, marginBottom: 24 }}>
          <div style={{ fontSize: 13, fontWeight: 700, color: T.ink, marginBottom: 12 }}>Details</div>
          {[
            ["Category", habit.category],
            ["Frequency", habit.freq],
            ["Reminder", habit.time || "Not set"],
            ["Total completions", Object.keys(habit.completions).length],
          ].map(([label, val]) => (
            <div key={label} style={{
              display: "flex", justifyContent: "space-between", alignItems: "center",
              paddingTop: 10, paddingBottom: 10, borderBottom: `1px solid ${T.border}`,
            }}>
              <span style={{ fontSize: 13, color: T.muted }}>{label}</span>
              <span style={{ fontSize: 13, fontWeight: 600, color: T.ink }}>{val}</span>
            </div>
          ))}
        </div>

        <button onClick={onDelete} style={{
          width: "100%", background: "#FFF0F0", border: "1.5px solid #FFC5C5",
          borderRadius: 14, padding: "13px 0", fontSize: 15, fontWeight: 600,
          color: "#C53030", cursor: "pointer", fontFamily: "inherit",
        }}>Delete habit</button>

        <div style={{ height: 24 }} />
      </div>
    </div>
  );
}

// ─── PROFILE SCREEN ───────────────────────────────────────────────────────────
function ProfileScreen({ habits }) {
  const totalDone = habits.reduce((s, h) => s + Object.keys(h.completions).length, 0);
  const topStreak = Math.max(...habits.map(h => h.streak));

  const settingItems = [
    { icon: "🔔", label: "Reminders", bg: T.sageLight },
    { icon: "🎨", label: "Appearance", bg: T.lavLight },
    { icon: "📊", label: "Export data", bg: T.blueLight },
    { icon: "🔒", label: "Privacy & data", bg: T.bg },
    { icon: "❓", label: "Help & support", bg: T.bg },
    { icon: "ℹ️", label: "About Habitly", bg: T.bg },
  ];

  return (
    <div style={{ flex: 1, overflowY: "auto", scrollbarWidth: "none" }}>
      {/* Profile hero */}
      <div style={{
        background: `linear-gradient(160deg, ${T.sage}, #1C2B2B)`,
        padding: "32px 16px 24px", display: "flex", flexDirection: "column", alignItems: "center", gap: 10,
      }}>
        <div style={{
          width: 76, height: 76, borderRadius: "50%", background: T.sageMid,
          display: "flex", alignItems: "center", justifyContent: "center",
          fontSize: 28, fontWeight: 700, color: T.ink, border: "3px solid rgba(255,255,255,0.3)",
        }}>AK</div>
        <div style={{ fontSize: 22, fontWeight: 700, color: "#fff" }}>Alex Kim</div>
        <div style={{ fontSize: 13, color: "rgba(255,255,255,0.55)" }}>Building better habits since Jan 2025</div>
        <div style={{ display: "flex", gap: 12, marginTop: 4 }}>
          <span style={{ background: "rgba(255,255,255,0.15)", color: "#fff", borderRadius: 20, padding: "4px 12px", fontSize: 12, fontWeight: 500 }}>🌟 Consistent</span>
          <span style={{ background: "rgba(255,255,255,0.15)", color: "#fff", borderRadius: 20, padding: "4px 12px", fontSize: 12, fontWeight: 500 }}>🏅 8 badges</span>
        </div>
      </div>

      {/* Quick stats */}
      <div style={{ display: "flex", gap: 8, padding: "14px 16px" }}>
        {[
          { num: topStreak, lbl: "Top streak" },
          { num: habits.length, lbl: "Habits" },
          { num: totalDone + 148, lbl: "Total done" },
          { num: 8, lbl: "Badges" },
        ].map(({ num, lbl }) => (
          <div key={lbl} style={{
            flex: 1, background: T.surface, border: `1px solid ${T.border}`, borderRadius: 12,
            padding: "12px 8px", textAlign: "center",
          }}>
            <div style={{ fontSize: 18, fontWeight: 700, color: T.sage }}>{num}</div>
            <div style={{ fontSize: 10, color: T.muted, fontWeight: 500, marginTop: 2 }}>{lbl}</div>
          </div>
        ))}
      </div>

      {/* Achievements */}
      <div style={{ padding: "0 16px 14px" }}>
        <div style={{ fontSize: 14, fontWeight: 700, color: T.ink, marginBottom: 10 }}>Achievements</div>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
          {achievements.map(a => (
            <div key={a.name} style={{
              background: a.earned ? T.sageLight : T.bg,
              border: `1px solid ${a.earned ? T.sageMid : T.border}`,
              borderRadius: 12, padding: "12px",
              opacity: a.earned ? 1 : 0.55,
            }}>
              <div style={{ fontSize: 24, marginBottom: 4 }}>{a.icon}</div>
              <div style={{ fontSize: 12, fontWeight: 700, color: a.earned ? T.sage : T.ink }}>{a.name}</div>
              <div style={{ fontSize: 11, color: T.muted, marginTop: 2 }}>{a.desc}</div>
            </div>
          ))}
        </div>
      </div>

      {/* Settings list */}
      <div style={{ padding: "0 16px", marginBottom: 4 }}>
        <div style={{ fontSize: 14, fontWeight: 700, color: T.ink, marginBottom: 10 }}>Settings</div>
        <div style={{ background: T.surface, border: `1px solid ${T.border}`, borderRadius: 16, overflow: "hidden" }}>
          {settingItems.map((s, i) => (
            <div key={s.label} style={{
              display: "flex", alignItems: "center", gap: 12,
              padding: "13px 16px",
              borderBottom: i < settingItems.length - 1 ? `1px solid ${T.border}` : "none",
              cursor: "pointer",
            }}>
              <div style={{ width: 34, height: 34, borderRadius: 9, background: s.bg, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 17, flexShrink: 0 }}>{s.icon}</div>
              <span style={{ flex: 1, fontSize: 15, color: T.ink }}>{s.label}</span>
              <span style={{ color: T.muted, fontSize: 16 }}>›</span>
            </div>
          ))}
        </div>
      </div>

      <div style={{ height: 20 }} />
    </div>
  );
}

// ─── MANAGE HABITS SCREEN ─────────────────────────────────────────────────────
function ManageScreen({ habits, onEdit, onDelete, onAdd, onBack }) {
  return (
    <div style={{ display: "flex", flexDirection: "column", flex: 1 }}>
      <div style={{
        padding: "14px 16px", display: "flex", alignItems: "center", gap: 12,
        borderBottom: `1px solid ${T.border}`, flexShrink: 0,
      }}>
        <BackBtn onClick={onBack} />
        <span style={{ fontSize: 17, fontWeight: 700, color: T.ink, flex: 1 }}>Manage habits</span>
        <button onClick={onAdd} style={{ fontSize: 22, color: T.sage, fontWeight: 600, background: "none", border: "none", cursor: "pointer" }}>+</button>
      </div>
      <div style={{ flex: 1, overflowY: "auto", padding: "12px 16px", scrollbarWidth: "none" }}>
        {habits.map(h => {
          const meta = categoryMeta[h.category] || { icon: "⭐", bg: T.bg };
          return (
            <div key={h.id} style={{
              background: T.surface, border: `1px solid ${T.border}`, borderRadius: 14,
              padding: "12px 14px", marginBottom: 10, display: "flex", alignItems: "center", gap: 12,
            }}>
              <div style={{ width: 38, height: 38, borderRadius: 10, background: meta.bg, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 18, flexShrink: 0 }}>
                {meta.icon}
              </div>
              <div style={{ flex: 1, minWidth: 0 }}>
                <div style={{ fontSize: 14, fontWeight: 600, color: T.ink }}>{h.name}</div>
                <div style={{ fontSize: 12, color: T.muted, marginTop: 2 }}>{h.category} · {h.freq} · 🔥 {h.streak}</div>
              </div>
              <button onClick={() => onEdit(h)} style={{ fontSize: 13, color: T.sage, fontWeight: 600, background: "none", border: "none", cursor: "pointer", padding: "4px 8px", fontFamily: "inherit" }}>Edit</button>
              <button onClick={() => onDelete(h.id)} style={{ fontSize: 13, color: T.rose, fontWeight: 600, background: "none", border: "none", cursor: "pointer", padding: "4px 8px", fontFamily: "inherit" }}>Del</button>
            </div>
          );
        })}
      </div>
    </div>
  );
}

// ─── ROOT APP ─────────────────────────────────────────────────────────────────
export default function HabitlyWellness() {
  const [habits, setHabits] = useState(seedHabits);
  const [screen, setScreen] = useState("home"); // home | stats | profile | add | edit | detail | manage
  const [toast, setToast] = useState({ msg: "", visible: false });
  const [activeHabit, setActiveHabit] = useState(null);
  const [editHabit, setEditHabit] = useState(null);
  const [nextId, setNextId] = useState(100);

  const showToast = useCallback((msg) => {
    setToast({ msg, visible: true });
    setTimeout(() => setToast(t => ({ ...t, visible: false })), 2000);
  }, []);

  const handleSaveHabit = (form) => {
    if (editHabit) {
      setHabits(prev => prev.map(h => h.id === editHabit.id ? { ...h, ...form } : h));
      showToast("✓ Habit updated");
    } else {
      setHabits(prev => [...prev, {
        id: nextId, ...form, streak: 0, best: 0, completions: {}, active: true,
      }]);
      setNextId(n => n + 1);
      showToast("✓ Habit created!");
    }
    setEditHabit(null);
    setScreen("home");
  };

  const handleDelete = (id) => {
    setHabits(prev => prev.filter(h => h.id !== id));
    showToast("Habit deleted");
    setScreen("home");
  };

  const goEdit = (h) => { setEditHabit(h); setScreen("add"); };
  const goDetail = (h) => { setActiveHabit(h); setScreen("detail"); };

  const tabItems = [
    { key: "home", label: "Home", icon: "🏠" },
    { key: "stats", label: "Stats", icon: "📊" },
    { key: "add", label: "Add", icon: "＋", fab: true },
    { key: "manage", label: "Habits", icon: "☑" },
    { key: "profile", label: "Profile", icon: "👤" },
  ];

  const noTab = ["add", "edit", "detail"].includes(screen);

  const renderScreen = () => {
    switch (screen) {
      case "home":    return <HomeScreen habits={habits} setHabits={setHabits} showToast={showToast} />;
      case "stats":   return <StatsScreen habits={habits} />;
      case "profile": return <ProfileScreen habits={habits} />;
      case "manage":  return (
        <ManageScreen
          habits={habits}
          onEdit={h => goEdit(h)}
          onDelete={handleDelete}
          onAdd={() => { setEditHabit(null); setScreen("add"); }}
          onBack={() => setScreen("home")}
        />
      );
      case "add":     return (
        <AddHabitScreen
          onBack={() => { setEditHabit(null); setScreen(editHabit ? "manage" : "home"); }}
          onSave={handleSaveHabit}
          editHabit={editHabit}
        />
      );
      case "detail":  return activeHabit ? (
        <HabitDetailScreen
          habit={habits.find(h => h.id === activeHabit.id) || activeHabit}
          onBack={() => setScreen("home")}
          onEdit={() => goEdit(activeHabit)}
          onDelete={() => handleDelete(activeHabit.id)}
        />
      ) : null;
      default: return null;
    }
  };

  return (
    <div style={{ minHeight: "100vh", background: "#E8EDEB", display: "flex", alignItems: "center", justifyContent: "center", padding: 24, fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif" }}>
      {/* Desktop sidebar mockup hint */}
      <div style={{ display: "none" }} className="desktop-hint" />

      {/* Phone shell */}
      <div style={{
        width: 375, height: 780, background: T.surface, borderRadius: 44,
        border: `8px solid ${T.ink}`, overflow: "hidden", display: "flex",
        flexDirection: "column", position: "relative",
        boxShadow: "0 32px 80px rgba(28,43,43,0.35), 0 0 0 1px #3A4A4A",
      }}>
        {/* Status bar */}
        <div style={{
          height: 44, display: "flex", alignItems: "flex-end", justifyContent: "space-between",
          padding: "0 24px 6px", fontSize: 12, fontWeight: 600, color: T.ink, flexShrink: 0,
          background: T.surface,
        }}>
          <span>9:41</span>
          <div style={{ width: 100, height: 22, background: T.ink, borderRadius: "0 0 14px 14px", position: "absolute", left: "50%", transform: "translateX(-50%)", top: 0 }} />
          <span>WiFi 🔋</span>
        </div>

        {/* Screen content */}
        <div style={{ flex: 1, display: "flex", flexDirection: "column", overflow: "hidden", background: T.bg }}>
          {renderScreen()}
        </div>

        {/* Tab bar */}
        {!noTab && (
          <div style={{
            height: 72, background: T.surface, borderTop: `1px solid ${T.border}`,
            display: "flex", alignItems: "flex-start", paddingTop: 8,
            justifyContent: "space-around", flexShrink: 0,
          }}>
            {tabItems.map(({ key, label, icon, fab }) => {
              const active = screen === key;
              if (fab) return (
                <button key={key} onClick={() => { setEditHabit(null); setScreen("add"); }} style={{
                  width: 52, height: 52, borderRadius: "50%", background: T.sage,
                  border: "none", display: "flex", alignItems: "center", justifyContent: "center",
                  cursor: "pointer", fontSize: 26, color: "#fff", marginTop: -10,
                  boxShadow: "0 4px 16px rgba(74,124,111,0.4)",
                }}>{icon}</button>
              );
              return (
                <button key={key} onClick={() => setScreen(key)} style={{
                  display: "flex", flexDirection: "column", alignItems: "center", gap: 3,
                  cursor: "pointer", padding: "4px 14px", borderRadius: 12, background: "none",
                  border: "none", fontFamily: "inherit",
                }}>
                  <span style={{ fontSize: 20 }}>{icon}</span>
                  <span style={{ fontSize: 10, color: active ? T.sage : T.muted, fontWeight: active ? 700 : 500 }}>{label}</span>
                  {active && <div style={{ width: 4, height: 4, borderRadius: "50%", background: T.sage, marginTop: 1 }} />}
                </button>
              );
            })}
          </div>
        )}
      </div>

      <Toast msg={toast.msg} visible={toast.visible} />
    </div>
  );
}
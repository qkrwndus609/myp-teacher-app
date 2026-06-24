# IB MYP 교사 도우미 - 코드 정리

생성일: 2026-06-24

## 프로젝트 구조

```
src/routes/_authenticated/  (로그인 필요 페이지)
  assessments.tsx
  bulk.tsx
  dashboard.tsx
  myp.tsx
  overview.tsx
  records.tsx
  students.tsx
  units.tsx

src/lib/  (서버 함수 & 유틸)
  ai.functions.ts
  auth-context.tsx
  constants.ts
  data.functions.ts
  error-capture.ts
  error-page.ts
  subject-guides.ts
  units.functions.ts
  utils.ts

supabase/migrations/  (DB 마이그레이션)
  20260601021413_78a870bd-111b-44c4-a1e7-3e4b8eb821e4.sql
  20260601021432_8d2f0bf4-0c5d-4e82-85b9-e11af5da38ed.sql
  20260603234915_d083cfa8-a15c-415e-ac45-df4845ca07a7.sql
  20260604002649_2d6e51ea-5e5c-45a2-b3d4-bcd6600a77ae.sql
```


---

## `src/routes/__root.tsx`

```tsx
import { QueryClient, QueryClientProvider, useQueryClient } from "@tanstack/react-query";
import {
  Outlet,
  Link,
  createRootRouteWithContext,
  useRouter,
  useRouterState,
  HeadContent,
  Scripts,
} from "@tanstack/react-router";
import { useEffect } from "react";

import appCss from "../styles.css?url";
import { AuthProvider, useAuth, signOut } from "@/lib/auth-context";
import { supabase } from "@/integrations/supabase/client";
import { Toaster } from "@/components/ui/sonner";
import { BookText, Users, ClipboardList, GraduationCap, LogOut, Sparkles, BookOpen, ListChecks, Wand2, LayoutGrid } from "lucide-react";

function NotFoundComponent() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-6xl font-bold text-foreground">404</h1>
        <p className="mt-3 text-muted-foreground">요청하신 페이지를 찾을 수 없습니다.</p>
        <Link to="/" className="mt-6 inline-flex rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground hover:opacity-90">홈으로</Link>
      </div>
    </div>
  );
}

function ErrorComponent({ error, reset }: { error: Error; reset: () => void }) {
  const router = useRouter();
  console.error(error);
  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-xl font-semibold">문제가 발생했어요</h1>
        <p className="mt-2 text-sm text-muted-foreground">{error.message}</p>
        <button onClick={() => { router.invalidate(); reset(); }} className="mt-4 rounded-md bg-primary px-4 py-2 text-sm text-primary-foreground">다시 시도</button>
      </div>
    </div>
  );
}

export const Route = createRootRouteWithContext<{ queryClient: QueryClient }>()({
  head: () => ({
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
      { title: "생기부 도우미 · MYP 교사용" },
      { name: "description", content: "MYP 중학교 교사를 위한 생활기록부 입력·AI 문장 도우미" },
    ],
    links: [{ rel: "stylesheet", href: appCss }],
  }),
  shellComponent: RootShell,
  component: RootComponent,
  notFoundComponent: NotFoundComponent,
  errorComponent: ErrorComponent,
});

function RootShell({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <head><HeadContent /></head>
      <body>{children}<Scripts /></body>
    </html>
  );
}

function RootComponent() {
  const { queryClient } = Route.useRouteContext();
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <AppShell />
        <Toaster richColors position="top-center" />
      </AuthProvider>
    </QueryClientProvider>
  );
}

function AppShell() {
  const { user, loading } = useAuth();
  const router = useRouter();
  const qc = useQueryClient();
  const pathname = useRouterState({ select: (s) => s.location.pathname });

  useEffect(() => {
    const { data: { subscription } } = supabase.auth.onAuthStateChange(() => {
      router.invalidate();
      qc.invalidateQueries();
    });
    return () => subscription.unsubscribe();
  }, [router, qc]);

  const showNav = !!user && pathname !== "/login" && pathname !== "/";

  return (
    <div className="min-h-screen">
      {showNav && (
        <header className="sticky top-0 z-30 border-b bg-paper/80 backdrop-blur">
          <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-3">
            <Link to="/dashboard" className="flex items-center gap-2 text-lg font-bold tracking-tight">
              <GraduationCap className="h-5 w-5 text-primary" />
              <span>생기부 도우미</span>
              <span className="ml-1 rounded-full bg-accent px-2 py-0.5 text-[10px] font-semibold text-accent-foreground">MYP</span>
            </Link>
            <nav className="flex items-center gap-1 text-sm">
              <NavLink to="/dashboard" icon={<BookText className="h-4 w-4" />}>대시보드</NavLink>
              <NavLink to="/students" icon={<Users className="h-4 w-4" />}>학생</NavLink>
              <NavLink to="/units" icon={<BookOpen className="h-4 w-4" />}>유닛</NavLink>
              <NavLink to="/overview" icon={<LayoutGrid className="h-4 w-4" />}>오버뷰</NavLink>
              <NavLink to="/assessments" icon={<ListChecks className="h-4 w-4" />}>평가계획</NavLink>
              <NavLink to="/records" icon={<ClipboardList className="h-4 w-4" />}>기록</NavLink>
              <NavLink to="/myp" icon={<Sparkles className="h-4 w-4" />}>MYP 평가</NavLink>
              <NavLink to="/bulk" icon={<Wand2 className="h-4 w-4" />}>일괄 AI</NavLink>
              <button onClick={() => signOut()} className="ml-3 inline-flex items-center gap-1 rounded-md px-3 py-1.5 text-muted-foreground hover:bg-muted">
                <LogOut className="h-4 w-4" />로그아웃
              </button>
            </nav>
          </div>
        </header>
      )}
      {loading ? <div className="flex min-h-[40vh] items-center justify-center text-sm text-muted-foreground">불러오는 중…</div> : <Outlet />}
    </div>
  );
}

function NavLink({ to, icon, children }: { to: string; icon: React.ReactNode; children: React.ReactNode }) {
  return (
    <Link to={to} className="inline-flex items-center gap-1.5 rounded-md px-3 py-1.5 hover:bg-muted [&.active]:bg-primary [&.active]:text-primary-foreground" activeProps={{ className: "active" }}>
      {icon}{children}
    </Link>
  );
}
```

---

## `src/routes/_authenticated/dashboard.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { useQuery } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { listStudents, listClasses } from "@/lib/data.functions";
import { Users, BookText, Sparkles, ClipboardList, ArrowRight } from "lucide-react";

export const Route = createFileRoute("/_authenticated/dashboard")({
  component: Dashboard,
});

function Dashboard() {
  const fetchStudents = useServerFn(listStudents);
  const fetchClasses = useServerFn(listClasses);
  const students = useQuery({ queryKey: ["students"], queryFn: () => fetchStudents() });
  const classes = useQuery({ queryKey: ["classes"], queryFn: () => fetchClasses() });

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <h1 className="font-serif text-3xl font-bold">대시보드</h1>
      <p className="mt-1 text-muted-foreground">오늘도 수고 많으세요. 학생들의 한 학기를 정리해 봅시다.</p>

      <div className="mt-8 grid gap-4 md:grid-cols-3">
        <StatCard label="등록된 학급" value={classes.data?.length ?? 0} icon={<BookText />} />
        <StatCard label="등록된 학생" value={students.data?.length ?? 0} icon={<Users />} />
        <StatCard label="이번 학기" value={`${new Date().getFullYear()}년`} icon={<Sparkles />} />
      </div>

      <div className="mt-10 grid gap-4 md:grid-cols-2">
        <QuickCard to="/students" title="학급·학생 등록" desc="학급을 만들고 학생 명단을 입력하세요." icon={<Users />} />
        <QuickCard to="/records" title="생기부 기록 입력" desc="교과세특·창체·행특을 학생별로 작성합니다." icon={<ClipboardList />} />
        <QuickCard to="/myp" title="MYP 평가 입력" desc="Criteria A–D 점수와 코멘트를 기록합니다." icon={<Sparkles />} />
      </div>
    </main>
  );
}

function StatCard({ label, value, icon }: { label: string; value: number | string; icon: React.ReactNode }) {
  return (
    <div className="rounded-2xl border bg-card p-6 shadow-sm">
      <div className="flex items-center justify-between">
        <span className="text-sm text-muted-foreground">{label}</span>
        <span className="text-primary [&>svg]:h-5 [&>svg]:w-5">{icon}</span>
      </div>
      <div className="mt-3 font-serif text-3xl font-bold">{value}</div>
    </div>
  );
}

function QuickCard({ to, title, desc, icon }: { to: string; title: string; desc: string; icon: React.ReactNode }) {
  return (
    <Link to={to} className="group flex items-center justify-between rounded-2xl border bg-card p-6 shadow-sm transition hover:border-primary/40 hover:shadow-md">
      <div className="flex items-start gap-4">
        <div className="rounded-lg bg-accent p-3 text-accent-foreground [&>svg]:h-5 [&>svg]:w-5">{icon}</div>
        <div>
          <h3 className="font-semibold">{title}</h3>
          <p className="text-sm text-muted-foreground">{desc}</p>
        </div>
      </div>
      <ArrowRight className="h-5 w-5 text-muted-foreground transition group-hover:translate-x-1 group-hover:text-primary" />
    </Link>
  );
}
```

---

## `src/routes/_authenticated/students.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useState } from "react";
import { toast } from "sonner";
import { listClasses, upsertClass, deleteClass, listStudents, upsertStudent, deleteStudent, bulkUpsertStudents } from "@/lib/data.functions";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogTrigger, DialogFooter, DialogDescription } from "@/components/ui/dialog";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Plus, Pencil, Trash2, Upload } from "lucide-react";

export const Route = createFileRoute("/_authenticated/students")({
  component: StudentsPage,
});

function StudentsPage() {
  const qc = useQueryClient();
  const fClasses = useServerFn(listClasses);
  const fStudents = useServerFn(listStudents);
  const classes = useQuery({ queryKey: ["classes"], queryFn: () => fClasses() });
  const students = useQuery({ queryKey: ["students"], queryFn: () => fStudents() });
  const [selectedClass, setSelectedClass] = useState<string | "all">("all");

  const filtered = (students.data ?? []).filter(s => selectedClass === "all" || s.class_id === selectedClass);

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <div className="flex items-end justify-between">
        <div>
          <h1 className="font-serif text-3xl font-bold">학급·학생 관리</h1>
          <p className="mt-1 text-muted-foreground">학급을 만들고 학생 명단을 추가하세요.</p>
        </div>
      </div>

      {/* Classes section */}
      <section className="mt-8 rounded-2xl border bg-card p-6">
        <div className="flex items-center justify-between">
          <h2 className="text-lg font-semibold">학급</h2>
          <ClassDialog onSaved={() => qc.invalidateQueries({ queryKey: ["classes"] })} />
        </div>
        <div className="mt-4 grid gap-3 md:grid-cols-3">
          {(classes.data ?? []).map(c => (
            <div key={c.id} className="flex items-center justify-between rounded-lg border bg-paper p-4">
              <div>
                <div className="font-medium">{c.name}</div>
                <div className="text-xs text-muted-foreground">{c.grade ?? "-"} · {c.year ?? "-"}</div>
              </div>
              <div className="flex gap-1">
                <ClassDialog existing={c} onSaved={() => qc.invalidateQueries({ queryKey: ["classes"] })} />
                <DeleteBtn id={c.id} kind="class" onDone={() => qc.invalidateQueries({ queryKey: ["classes"] })} />
              </div>
            </div>
          ))}
          {classes.data?.length === 0 && <p className="col-span-full text-sm text-muted-foreground">등록된 학급이 없습니다.</p>}
        </div>
      </section>

      {/* Students section */}
      <section className="mt-8 rounded-2xl border bg-card p-6">
        <div className="flex flex-wrap items-center justify-between gap-3">
          <h2 className="text-lg font-semibold">학생</h2>
          <div className="flex items-center gap-2">
            <Select value={selectedClass} onValueChange={(v) => setSelectedClass(v as any)}>
              <SelectTrigger className="w-44"><SelectValue placeholder="학급 필터" /></SelectTrigger>
              <SelectContent>
                <SelectItem value="all">전체 학급</SelectItem>
                {(classes.data ?? []).map(c => <SelectItem key={c.id} value={c.id}>{c.name}</SelectItem>)}
              </SelectContent>
            </Select>
            <BulkStudentDialog classes={classes.data ?? []} defaultClassId={selectedClass !== "all" ? selectedClass : ""} onSaved={() => qc.invalidateQueries({ queryKey: ["students"] })} />
            <StudentDialog classes={classes.data ?? []} onSaved={() => qc.invalidateQueries({ queryKey: ["students"] })} />
          </div>
        </div>
        <div className="mt-4 overflow-hidden rounded-lg border">
          <table className="w-full text-sm">
            <thead className="bg-muted/50 text-left">
              <tr>
                <th className="px-4 py-2 w-16">번호</th>
                <th className="px-4 py-2">이름</th>
                <th className="px-4 py-2">학급</th>
                <th className="px-4 py-2">메모</th>
                <th className="px-4 py-2 w-24"></th>
              </tr>
            </thead>
            <tbody>
              {filtered.map(s => {
                const cls = classes.data?.find(c => c.id === s.class_id);
                return (
                  <tr key={s.id} className="border-t">
                    <td className="px-4 py-2">{s.number ?? "-"}</td>
                    <td className="px-4 py-2 font-medium">{s.name}</td>
                    <td className="px-4 py-2 text-muted-foreground">{cls?.name ?? "-"}</td>
                    <td className="px-4 py-2 text-muted-foreground truncate max-w-xs">{s.notes ?? ""}</td>
                    <td className="px-4 py-2">
                      <div className="flex gap-1">
                        <StudentDialog existing={s} classes={classes.data ?? []} onSaved={() => qc.invalidateQueries({ queryKey: ["students"] })} />
                        <DeleteBtn id={s.id} kind="student" onDone={() => qc.invalidateQueries({ queryKey: ["students"] })} />
                      </div>
                    </td>
                  </tr>
                );
              })}
              {filtered.length === 0 && <tr><td colSpan={5} className="px-4 py-6 text-center text-muted-foreground">등록된 학생이 없습니다.</td></tr>}
            </tbody>
          </table>
        </div>
      </section>
    </main>
  );
}

function ClassDialog({ existing, onSaved }: { existing?: any; onSaved: () => void }) {
  const [open, setOpen] = useState(false);
  const [name, setName] = useState(existing?.name ?? "");
  const [grade, setGrade] = useState(existing?.grade ?? "");
  const [year, setYear] = useState<string>(existing?.year?.toString() ?? new Date().getFullYear().toString());
  const fn = useServerFn(upsertClass);
  const mu = useMutation({
    mutationFn: () => fn({ data: { id: existing?.id, name, grade: grade || null, year: year ? Number(year) : null } }),
    onSuccess: () => { toast.success("저장되었습니다"); onSaved(); setOpen(false); },
    onError: (e: Error) => toast.error(e.message),
  });

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        {existing ? <Button size="icon" variant="ghost"><Pencil className="h-4 w-4" /></Button> : <Button size="sm"><Plus className="h-4 w-4" />학급 추가</Button>}
      </DialogTrigger>
      <DialogContent>
        <DialogHeader><DialogTitle>{existing ? "학급 수정" : "학급 추가"}</DialogTitle></DialogHeader>
        <div className="space-y-3">
          <div><Label>학급명</Label><Input value={name} onChange={(e) => setName(e.target.value)} placeholder="예: 2학년 3반" /></div>
          <div className="grid grid-cols-2 gap-3">
            <div><Label>학년</Label><Input value={grade} onChange={(e) => setGrade(e.target.value)} placeholder="예: 2학년" /></div>
            <div><Label>학년도</Label><Input type="number" value={year} onChange={(e) => setYear(e.target.value)} /></div>
          </div>
        </div>
        <DialogFooter><Button onClick={() => mu.mutate()} disabled={!name || mu.isPending}>저장</Button></DialogFooter>
      </DialogContent>
    </Dialog>
  );
}

function StudentDialog({ existing, classes, onSaved }: { existing?: any; classes: any[]; onSaved: () => void }) {
  const [open, setOpen] = useState(false);
  const [name, setName] = useState(existing?.name ?? "");
  const [number, setNumber] = useState<string>(existing?.number?.toString() ?? "");
  const [classId, setClassId] = useState<string>(existing?.class_id ?? "");
  const [notes, setNotes] = useState(existing?.notes ?? "");
  const fn = useServerFn(upsertStudent);
  const mu = useMutation({
    mutationFn: () => fn({ data: { id: existing?.id, name, number: number ? Number(number) : null, class_id: classId || null, notes: notes || null } }),
    onSuccess: () => { toast.success("저장되었습니다"); onSaved(); setOpen(false); if (!existing) { setName(""); setNumber(""); setNotes(""); } },
    onError: (e: Error) => toast.error(e.message),
  });

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        {existing ? <Button size="icon" variant="ghost"><Pencil className="h-4 w-4" /></Button> : <Button size="sm"><Plus className="h-4 w-4" />학생 추가</Button>}
      </DialogTrigger>
      <DialogContent>
        <DialogHeader><DialogTitle>{existing ? "학생 수정" : "학생 추가"}</DialogTitle></DialogHeader>
        <div className="space-y-3">
          <div className="grid grid-cols-3 gap-3">
            <div><Label>번호</Label><Input type="number" value={number} onChange={(e) => setNumber(e.target.value)} /></div>
            <div className="col-span-2"><Label>이름</Label><Input value={name} onChange={(e) => setName(e.target.value)} /></div>
          </div>
          <div>
            <Label>학급</Label>
            <Select value={classId} onValueChange={setClassId}>
              <SelectTrigger><SelectValue placeholder="학급 선택" /></SelectTrigger>
              <SelectContent>{classes.map(c => <SelectItem key={c.id} value={c.id}>{c.name}</SelectItem>)}</SelectContent>
            </Select>
          </div>
          <div><Label>메모</Label><Input value={notes} onChange={(e) => setNotes(e.target.value)} placeholder="개인 메모(선택)" /></div>
        </div>
        <DialogFooter><Button onClick={() => mu.mutate()} disabled={!name || mu.isPending}>저장</Button></DialogFooter>
      </DialogContent>
    </Dialog>
  );
}

function DeleteBtn({ id, kind, onDone }: { id: string; kind: "class" | "student"; onDone: () => void }) {
  const delClass = useServerFn(deleteClass);
  const delStudent = useServerFn(deleteStudent);
  const mu = useMutation({
    mutationFn: () => (kind === "class" ? delClass({ data: { id } }) : delStudent({ data: { id } })),
    onSuccess: () => { toast.success("삭제되었습니다"); onDone(); },
    onError: (e: Error) => toast.error(e.message),
  });
  return (
    <Button size="icon" variant="ghost" onClick={() => { if (confirm("정말 삭제할까요?")) mu.mutate(); }}>
      <Trash2 className="h-4 w-4 text-destructive" />
    </Button>
  );
}

function BulkStudentDialog({ classes, defaultClassId, onSaved }: { classes: any[]; defaultClassId?: string; onSaved: () => void }) {
  const [open, setOpen] = useState(false);
  const [classId, setClassId] = useState<string>(defaultClassId ?? "");
  const [text, setText] = useState("");
  const fn = useServerFn(bulkUpsertStudents);

  const parsed = text.split("\n").map(l => l.trim()).filter(Boolean).map(line => {
    // 지원 포맷: "번호,이름,메모" / "번호\t이름\t메모" / "이름" 단독
    const parts = line.split(/[,\t]/).map(p => p.trim());
    let number: number | null = null;
    let name = "";
    let notes: string | null = null;
    if (parts.length === 1) {
      name = parts[0];
    } else {
      const n = Number(parts[0]);
      if (!isNaN(n) && parts[1]) { number = n; name = parts[1]; notes = parts[2] || null; }
      else { name = parts[0]; notes = parts.slice(1).join(", ") || null; }
    }
    return { number, name, notes };
  }).filter(s => s.name.length > 0 && s.name.length <= 40);

  const mu = useMutation({
    mutationFn: () => fn({ data: { class_id: classId || null, students: parsed } }),
    onSuccess: (r) => { toast.success(`${r.count}명 추가되었습니다`); onSaved(); setOpen(false); setText(""); },
    onError: (e: Error) => toast.error(e.message),
  });

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        <Button size="sm" variant="outline"><Upload className="h-4 w-4" />일괄 추가</Button>
      </DialogTrigger>
      <DialogContent className="max-w-xl">
        <DialogHeader>
          <DialogTitle>학생 일괄 추가</DialogTitle>
          <DialogDescription>한 줄에 한 명씩. 형식: <code className="rounded bg-muted px-1">번호,이름,메모</code> (탭/콤마 구분, 엑셀에서 복붙 가능)</DialogDescription>
        </DialogHeader>
        <div className="space-y-3">
          <div>
            <Label>학급</Label>
            <Select value={classId} onValueChange={setClassId}>
              <SelectTrigger><SelectValue placeholder="학급 선택 (선택사항)" /></SelectTrigger>
              <SelectContent>{classes.map(c => <SelectItem key={c.id} value={c.id}>{c.name}</SelectItem>)}</SelectContent>
            </Select>
          </div>
          <div>
            <Label>명단</Label>
            <Textarea value={text} onChange={(e) => setText(e.target.value)} rows={12}
              placeholder={"1,홍길동\n2,김철수,반장\n3,이영희"} className="font-mono text-sm" />
            <p className="mt-1 text-xs text-muted-foreground">미리보기: {parsed.length}명 인식됨 (최대 200명)</p>
          </div>
        </div>
        <DialogFooter>
          <Button onClick={() => mu.mutate()} disabled={parsed.length === 0 || mu.isPending}>
            {mu.isPending ? "추가 중…" : `${parsed.length}명 추가`}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

---

## `src/routes/_authenticated/records.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useMemo, useState } from "react";
import { toast } from "sonner";
import { listStudents, listRecords, upsertRecord, deleteRecord } from "@/lib/data.functions";
import { generateText } from "@/lib/ai.functions";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { Label } from "@/components/ui/label";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Input } from "@/components/ui/input";
import { Tabs, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Sparkles, Save, Trash2, Copy, Wand2 } from "lucide-react";
import { SUBJECTS, CATEGORIES, SEMESTERS, byteLength } from "@/lib/constants";

export const Route = createFileRoute("/_authenticated/records")({
  component: RecordsPage,
});

function RecordsPage() {
  const qc = useQueryClient();
  const fStudents = useServerFn(listStudents);
  const fRecords = useServerFn(listRecords);
  const students = useQuery({ queryKey: ["students"], queryFn: () => fStudents() });

  const [studentId, setStudentId] = useState<string>("");
  const [category, setCategory] = useState<string>(CATEGORIES[0].id);
  const [subject, setSubject] = useState<string>("국어");
  const [semester, setSemester] = useState<string>("1학기");
  const [content, setContent] = useState<string>("");
  const [editingId, setEditingId] = useState<string | undefined>(undefined);
  const [aiInput, setAiInput] = useState("");

  const records = useQuery({
    queryKey: ["records", studentId],
    queryFn: () => fRecords({ data: { student_id: studentId } }),
    enabled: !!studentId,
  });

  const filtered = useMemo(
    () => (records.data ?? []).filter(r => r.category === category),
    [records.data, category]
  );

  const saveFn = useServerFn(upsertRecord);
  const save = useMutation({
    mutationFn: () => saveFn({
      data: {
        id: editingId,
        student_id: studentId,
        category,
        subject: category === "교과세특" ? subject : null,
        semester,
        content,
      },
    }),
    onSuccess: () => {
      toast.success("저장되었습니다");
      qc.invalidateQueries({ queryKey: ["records", studentId] });
      setContent(""); setEditingId(undefined);
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const delFn = useServerFn(deleteRecord);
  const del = useMutation({
    mutationFn: (id: string) => delFn({ data: { id } }),
    onSuccess: () => { toast.success("삭제되었습니다"); qc.invalidateQueries({ queryKey: ["records", studentId] }); },
  });

  // AI
  const aiFn = useServerFn(generateText);
  const ai = useMutation({
    mutationFn: (mode: "generate" | "polish" | "shorten" | "feedback") =>
      aiFn({ data: { mode, subject, input: mode === "generate" ? aiInput : content } }),
    onSuccess: (res) => { setContent(res.text); toast.success("AI가 작성했어요"); },
    onError: (e: Error) => toast.error(e.message),
  });

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <h1 className="font-serif text-3xl font-bold">생기부 기록 입력</h1>
      <p className="mt-1 text-muted-foreground">학생과 영역을 선택하고 기록을 작성하세요. AI가 문장을 다듬어 드립니다.</p>

      <div className="mt-6 grid gap-6 lg:grid-cols-[1fr_2fr]">
        {/* Left: filters & list */}
        <aside className="space-y-4">
          <div className="rounded-2xl border bg-card p-5">
            <Label>학생 선택</Label>
            <Select value={studentId} onValueChange={(v) => { setStudentId(v); setEditingId(undefined); setContent(""); }}>
              <SelectTrigger className="mt-1"><SelectValue placeholder="학생을 선택하세요" /></SelectTrigger>
              <SelectContent>
                {(students.data ?? []).map(s => (
                  <SelectItem key={s.id} value={s.id}>
                    {s.number ? `${s.number}번 ` : ""}{s.name}
                  </SelectItem>
                ))}
              </SelectContent>
            </Select>

            <div className="mt-4">
              <Label>학기</Label>
              <Select value={semester} onValueChange={setSemester}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SEMESTERS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
          </div>

          {studentId && (
            <div className="rounded-2xl border bg-card p-5">
              <div className="mb-3 text-sm font-semibold">{category} 기록</div>
              <ul className="space-y-2 max-h-96 overflow-auto">
                {filtered.map(r => (
                  <li key={r.id} className="rounded-lg border bg-paper p-3 text-sm">
                    <div className="mb-1 flex items-center justify-between text-xs text-muted-foreground">
                      <span>{r.subject ?? "-"} · {r.semester ?? "-"}</span>
                      <div className="flex gap-1">
                        <button onClick={() => { setEditingId(r.id); setContent(r.content); setSubject(r.subject ?? "국어"); setSemester(r.semester ?? "1학기"); }} className="hover:text-primary">편집</button>
                        <button onClick={() => del.mutate(r.id)} className="hover:text-destructive">삭제</button>
                      </div>
                    </div>
                    <p className="line-clamp-3">{r.content}</p>
                  </li>
                ))}
                {filtered.length === 0 && <li className="text-xs text-muted-foreground">기록이 없습니다.</li>}
              </ul>
            </div>
          )}
        </aside>

        {/* Right: editor */}
        <section className="space-y-4">
          <Tabs value={category} onValueChange={(v) => { setCategory(v); setEditingId(undefined); setContent(""); }}>
            <TabsList className="flex-wrap h-auto">
              {CATEGORIES.map(c => <TabsTrigger key={c.id} value={c.id}>{c.id}</TabsTrigger>)}
            </TabsList>
          </Tabs>

          <div className="rounded-2xl border bg-card p-6">
            {category === "교과세특" && (
              <div className="mb-4">
                <Label>교과</Label>
                <Select value={subject} onValueChange={setSubject}>
                  <SelectTrigger className="mt-1 w-60"><SelectValue /></SelectTrigger>
                  <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
                </Select>
              </div>
            )}

            {/* AI quick generate */}
            <div className="mb-4 rounded-lg border border-dashed bg-accent/40 p-4">
              <div className="mb-2 flex items-center gap-2 text-sm font-semibold"><Sparkles className="h-4 w-4 text-primary" />AI 문장 만들기</div>
              <Input
                placeholder="키워드/메모: 예) 모둠 발표 적극 참여, 분수 개념 어려워했지만 끝까지 노력함"
                value={aiInput}
                onChange={(e) => setAiInput(e.target.value)}
              />
              <div className="mt-2 flex flex-wrap gap-2">
                <Button size="sm" variant="default" onClick={() => ai.mutate("generate")} disabled={!aiInput || ai.isPending}>
                  <Wand2 className="h-4 w-4" />키워드로 생성
                </Button>
                <Button size="sm" variant="secondary" onClick={() => ai.mutate("polish")} disabled={!content || ai.isPending}>다듬기</Button>
                <Button size="sm" variant="secondary" onClick={() => ai.mutate("shorten")} disabled={!content || ai.isPending}>줄이기</Button>
                {category === "피드백" && <Button size="sm" variant="secondary" onClick={() => ai.mutate("feedback")} disabled={!content || ai.isPending}>피드백 어조로</Button>}
                {ai.isPending && <span className="text-xs text-muted-foreground">AI가 작성 중…</span>}
              </div>
            </div>

            <Label>본문</Label>
            <Textarea
              className="mt-1 min-h-[260px] font-serif text-base leading-relaxed"
              value={content}
              onChange={(e) => setContent(e.target.value)}
              placeholder={studentId ? "여기에 직접 작성하거나, 위 AI 도구로 초안을 만든 뒤 다듬으세요." : "먼저 학생을 선택하세요."}
              disabled={!studentId}
            />
            <div className="mt-2 flex items-center justify-between text-xs text-muted-foreground">
              <span>{content.length}자 · {byteLength(content)} byte</span>
              <div className="flex gap-2">
                <Button size="sm" variant="ghost" onClick={() => { navigator.clipboard.writeText(content); toast.success("복사됨"); }} disabled={!content}>
                  <Copy className="h-4 w-4" />복사
                </Button>
                <Button size="sm" onClick={() => save.mutate()} disabled={!studentId || !content || save.isPending}>
                  <Save className="h-4 w-4" />{editingId ? "수정 저장" : "저장"}
                </Button>
                {editingId && <Button size="sm" variant="ghost" onClick={() => { setEditingId(undefined); setContent(""); }}><Trash2 className="h-4 w-4" />취소</Button>}
              </div>
            </div>
          </div>
        </section>
      </div>
    </main>
  );
}
```

---

## `src/routes/_authenticated/myp.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useState } from "react";
import { toast } from "sonner";
import { listStudents, listMyp, upsertMyp, deleteMyp } from "@/lib/data.functions";
import { generateText } from "@/lib/ai.functions";
import { Button } from "@/components/ui/button";
import { Label } from "@/components/ui/label";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { SUBJECTS, SEMESTERS, MYP_CRITERIA } from "@/lib/constants";
import { Sparkles, Save, Trash2 } from "lucide-react";

export const Route = createFileRoute("/_authenticated/myp")({
  component: MypPage,
});

function MypPage() {
  const qc = useQueryClient();
  const fStudents = useServerFn(listStudents);
  const fMyp = useServerFn(listMyp);
  const students = useQuery({ queryKey: ["students"], queryFn: () => fStudents() });

  const [studentId, setStudentId] = useState("");
  const [subject, setSubject] = useState("국어");
  const [semester, setSemester] = useState<string>("1학기");
  const [a, setA] = useState<string>(""); const [b, setB] = useState<string>(""); const [c, setC] = useState<string>(""); const [d, setD] = useState<string>("");
  const [comment, setComment] = useState("");
  const [editingId, setEditingId] = useState<string | undefined>();

  const list = useQuery({
    queryKey: ["myp", studentId],
    queryFn: () => fMyp({ data: { student_id: studentId } }),
    enabled: !!studentId,
  });

  const total = [a, b, c, d].map(v => Number(v) || 0).reduce((x, y) => x + y, 0);

  const saveFn = useServerFn(upsertMyp);
  const save = useMutation({
    mutationFn: () => saveFn({
      data: {
        id: editingId, student_id: studentId, subject, semester,
        criterion_a: a === "" ? null : Number(a),
        criterion_b: b === "" ? null : Number(b),
        criterion_c: c === "" ? null : Number(c),
        criterion_d: d === "" ? null : Number(d),
        comment: comment || null,
      },
    }),
    onSuccess: () => {
      toast.success("저장되었습니다");
      qc.invalidateQueries({ queryKey: ["myp", studentId] });
      setEditingId(undefined); setA(""); setB(""); setC(""); setD(""); setComment("");
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const delFn = useServerFn(deleteMyp);
  const del = useMutation({
    mutationFn: (id: string) => delFn({ data: { id } }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["myp", studentId] }),
  });

  const aiFn = useServerFn(generateText);
  const ai = useMutation({
    mutationFn: () => aiFn({
      data: {
        mode: "myp_comment",
        subject,
        input: `Criterion A:${a||0}, B:${b||0}, C:${c||0}, D:${d||0}. 메모: ${comment || "(없음)"}`,
      },
    }),
    onSuccess: (r) => { setComment(r.text); toast.success("AI 코멘트 생성"); },
    onError: (e: Error) => toast.error(e.message),
  });

  const loadEdit = (row: any) => {
    setEditingId(row.id); setSubject(row.subject); setSemester(row.semester ?? "1학기");
    setA(row.criterion_a?.toString() ?? ""); setB(row.criterion_b?.toString() ?? "");
    setC(row.criterion_c?.toString() ?? ""); setD(row.criterion_d?.toString() ?? "");
    setComment(row.comment ?? "");
  };

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <h1 className="font-serif text-3xl font-bold">MYP 평가</h1>
      <p className="mt-1 text-muted-foreground">교과별 Criteria A–D 점수와 코멘트를 입력합니다. (0~8점)</p>

      <div className="mt-6 grid gap-6 lg:grid-cols-[1fr_2fr]">
        <aside className="space-y-4">
          <div className="rounded-2xl border bg-card p-5">
            <Label>학생</Label>
            <Select value={studentId} onValueChange={(v) => { setStudentId(v); setEditingId(undefined); }}>
              <SelectTrigger className="mt-1"><SelectValue placeholder="학생 선택" /></SelectTrigger>
              <SelectContent>
                {(students.data ?? []).map(s => (
                  <SelectItem key={s.id} value={s.id}>{s.number ? `${s.number}번 ` : ""}{s.name}</SelectItem>
                ))}
              </SelectContent>
            </Select>
          </div>

          {studentId && (
            <div className="rounded-2xl border bg-card p-5">
              <div className="mb-3 text-sm font-semibold">기존 평가</div>
              <ul className="space-y-2 max-h-96 overflow-auto">
                {(list.data ?? []).map(r => (
                  <li key={r.id} className="rounded-lg border bg-paper p-3 text-sm">
                    <div className="flex items-center justify-between">
                      <div>
                        <div className="font-medium">{r.subject} · {r.semester}</div>
                        <div className="text-xs text-muted-foreground mt-0.5">
                          A {r.criterion_a ?? "-"} · B {r.criterion_b ?? "-"} · C {r.criterion_c ?? "-"} · D {r.criterion_d ?? "-"}
                        </div>
                      </div>
                      <div className="flex gap-1">
                        <button className="text-xs hover:text-primary" onClick={() => loadEdit(r)}>편집</button>
                        <button className="text-xs hover:text-destructive" onClick={() => del.mutate(r.id)}>삭제</button>
                      </div>
                    </div>
                  </li>
                ))}
                {list.data?.length === 0 && <li className="text-xs text-muted-foreground">기록이 없습니다.</li>}
              </ul>
            </div>
          )}
        </aside>

        <section className="rounded-2xl border bg-card p-6">
          <div className="grid grid-cols-2 gap-3">
            <div>
              <Label>교과</Label>
              <Select value={subject} onValueChange={setSubject}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>학기</Label>
              <Select value={semester} onValueChange={setSemester}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SEMESTERS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
          </div>

          <div className="mt-5 grid grid-cols-4 gap-3">
            {MYP_CRITERIA.map((cr, i) => {
              const val = [a, b, c, d][i]; const set = [setA, setB, setC, setD][i];
              return (
                <div key={cr.key}>
                  <Label>{cr.label}</Label>
                  <Input type="number" min={0} max={8} value={val} onChange={(e) => set(e.target.value)} className="mt-1 text-center text-lg font-semibold" />
                </div>
              );
            })}
          </div>
          <div className="mt-3 text-right text-sm text-muted-foreground">합계 <span className="font-semibold text-foreground">{total}</span> / 32</div>

          <div className="mt-6">
            <div className="flex items-center justify-between">
              <Label>코멘트</Label>
              <Button size="sm" variant="secondary" onClick={() => ai.mutate()} disabled={ai.isPending}>
                <Sparkles className="h-4 w-4" />AI 코멘트 생성
              </Button>
            </div>
            <Textarea className="mt-1 min-h-[180px] font-serif text-base leading-relaxed" value={comment} onChange={(e) => setComment(e.target.value)} placeholder="학생·학부모용 코멘트" />
          </div>

          <div className="mt-4 flex justify-end gap-2">
            {editingId && <Button variant="ghost" onClick={() => { setEditingId(undefined); setA(""); setB(""); setC(""); setD(""); setComment(""); }}><Trash2 className="h-4 w-4" />취소</Button>}
            <Button onClick={() => save.mutate()} disabled={!studentId || save.isPending}><Save className="h-4 w-4" />{editingId ? "수정 저장" : "저장"}</Button>
          </div>
        </section>
      </div>
    </main>
  );
}
```

---

## `src/routes/_authenticated/units.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useState } from "react";
import { toast } from "sonner";
import { listUnits, upsertUnit, deleteUnit } from "@/lib/units.functions";
import { generateText } from "@/lib/ai.functions";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { SUBJECTS, SEMESTERS } from "@/lib/constants";
import { Sparkles, Save, Trash2, Plus, Download, Lightbulb } from "lucide-react";

export const Route = createFileRoute("/_authenticated/units")({
  component: UnitsPage,
});

type UnitForm = {
  id?: string;
  title: string;
  subject: string;
  grade: string;
  semester: string;
  hours: string;
  key_concept: string;
  related_concepts: string;
  global_context: string;
  statement_of_inquiry: string;
  inquiry_questions: string;
  atl_skills: string;
  learner_profile: string;
  content_summary: string;
  reflection: string;
  summative: string;
};

const emptyForm: UnitForm = {
  title: "", subject: "국어", grade: "1학년", semester: "1학기", hours: "",
  key_concept: "", related_concepts: "", global_context: "", statement_of_inquiry: "",
  inquiry_questions: "", atl_skills: "", learner_profile: "", content_summary: "", reflection: "",
  summative: "",
};

const GLOBAL_CONTEXTS = [
  "Identities and relationships",
  "Orientation in space and time",
  "Personal and cultural expression",
  "Scientific and technical innovation",
  "Globalization and sustainability",
  "Fairness and development",
];

function UnitsPage() {
  const qc = useQueryClient();
  const fList = useServerFn(listUnits);
  const units = useQuery({ queryKey: ["units"], queryFn: () => fList() });
  const [form, setForm] = useState<UnitForm>(emptyForm);
  const [aiNote, setAiNote] = useState("");

  const set = <K extends keyof UnitForm>(k: K, v: UnitForm[K]) => setForm(f => ({ ...f, [k]: v }));

  const saveFn = useServerFn(upsertUnit);
  const save = useMutation({
    mutationFn: () => saveFn({
      data: {
        id: form.id,
        title: form.title,
        subject: form.subject || null,
        grade: form.grade || null,
        semester: form.semester || null,
        hours: form.hours ? Number(form.hours) : null,
        key_concept: form.key_concept || null,
        related_concepts: form.related_concepts || null,
        global_context: form.global_context || null,
        statement_of_inquiry: form.statement_of_inquiry || null,
        inquiry_questions: form.inquiry_questions || null,
        atl_skills: form.atl_skills || null,
        learner_profile: form.learner_profile || null,
        content_summary: form.content_summary || null,
        reflection: form.reflection || null,
        summative: form.summative || null,
      },
    }),
    onSuccess: () => { toast.success("저장되었습니다"); qc.invalidateQueries({ queryKey: ["units"] }); },
    onError: (e: Error) => toast.error(e.message),
  });

  const delFn = useServerFn(deleteUnit);
  const del = useMutation({
    mutationFn: (id: string) => delFn({ data: { id } }),
    onSuccess: () => { toast.success("삭제되었습니다"); qc.invalidateQueries({ queryKey: ["units"] }); setForm(emptyForm); },
  });

  const aiFn = useServerFn(generateText);
  const ai = useMutation({
    mutationFn: () => aiFn({
      data: {
        mode: "unit_plan",
        subject: form.subject,
        input: `교과:${form.subject}, 학년:${form.grade}, 학기:${form.semester}, 단원:${form.title || "(미정)"}\n메모: ${aiNote || form.content_summary || "(없음)"}`,
      },
    }),
    onSuccess: (r) => {
      const t = r.text;
      const get = (h: string) => {
        const re = new RegExp(`##\\s*${h}[^\\n]*\\n([\\s\\S]*?)(?=\\n##\\s|$)`, "i");
        return (t.match(re)?.[1] ?? "").trim();
      };
      setForm(f => ({
        ...f,
        key_concept: get("Key Concept") || f.key_concept,
        related_concepts: get("Related Concepts") || f.related_concepts,
        global_context: get("Global Context") || f.global_context,
        statement_of_inquiry: get("Statement of Inquiry") || f.statement_of_inquiry,
        inquiry_questions: get("Inquiry Questions") || f.inquiry_questions,
        atl_skills: get("ATL Skills") || f.atl_skills,
        learner_profile: get("Learner Profile") || f.learner_profile,
        content_summary: get("차시") || get("학습 흐름") || f.content_summary || t,
      }));
      toast.success("AI 초안이 채워졌습니다");
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const sumAi = useMutation({
    mutationFn: () => aiFn({
      data: {
        mode: "assessment_plan",
        subject: form.subject,
        input: `교과:${form.subject}, 학년:${form.grade}, 단원:${form.title || "(미정)"}, Key Concept:${form.key_concept}, SOI:${form.statement_of_inquiry}\n메모:${aiNote || "(없음)"}\n\n총괄평가 아이디어 2~3개를 제안하고, 각각에 활용할 Criterion(A–D)을 명시.`,
      },
    }),
    onSuccess: (r) => {
      setForm(f => ({ ...f, summative: f.summative ? `${f.summative}\n\n${r.text}` : r.text }));
      toast.success("총괄평가 아이디어가 추가되었습니다");
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const downloadDoc = (ext: "doc" | "docx") => {
    const esc = (s: string) => (s || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/\n/g, "<br/>");
    const row = (label: string, value: string) =>
      `<tr><td style="border:1px solid #999;padding:6px;background:#f3f3f3;width:30%;font-weight:bold;">${label}</td><td style="border:1px solid #999;padding:6px;">${esc(value)}</td></tr>`;
    const html = `<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40"><head><meta charset="utf-8"><title>${esc(form.title)}</title></head><body style="font-family:'맑은 고딕',sans-serif;font-size:11pt;">
        <h1 style="font-size:18pt;">MYP Unit Planner — ${esc(form.title)}</h1>
        <table style="border-collapse:collapse;width:100%;">
          ${row("교과", form.subject)}
          ${row("학년 / 학기", `${form.grade} / ${form.semester}`)}
          ${row("차시(시간)", form.hours)}
          ${row("Key Concept", form.key_concept)}
          ${row("Related Concepts", form.related_concepts)}
          ${row("Global Context", form.global_context)}
          ${row("Statement of Inquiry", form.statement_of_inquiry)}
          ${row("Inquiry Questions", form.inquiry_questions)}
          ${row("ATL Skills", form.atl_skills)}
          ${row("Learner Profile", form.learner_profile)}
          ${row("Summative Assessment 총괄평가", form.summative)}
          ${row("차시별 학습 흐름", form.content_summary)}
          ${row("Reflection 수업 성찰", form.reflection)}
        </table>
      </body></html>`;
    const blob = new Blob(["\ufeff", html], { type: "application/msword" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `${form.title || "unit"}.${ext}`;
    a.click();
    URL.revokeObjectURL(url);
  };


  const loadEdit = (u: any) => setForm({
    id: u.id, title: u.title, subject: u.subject ?? "국어", grade: u.grade ?? "1학년",
    semester: u.semester ?? "1학기", hours: u.hours?.toString() ?? "",
    key_concept: u.key_concept ?? "", related_concepts: u.related_concepts ?? "",
    global_context: u.global_context ?? "", statement_of_inquiry: u.statement_of_inquiry ?? "",
    inquiry_questions: u.inquiry_questions ?? "", atl_skills: u.atl_skills ?? "",
    learner_profile: u.learner_profile ?? "", content_summary: u.content_summary ?? "",
    reflection: u.reflection ?? "", summative: u.summative ?? "",
  });

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="font-serif text-3xl font-bold">유닛 플래너</h1>
          <p className="mt-1 text-muted-foreground">MYP Unit Planner — 키 컨셉, 글로벌 컨텍스트, 탐구 질문, ATL 등을 한 화면에서 작성합니다.</p>
        </div>
        <Button variant="outline" onClick={() => setForm(emptyForm)}><Plus className="h-4 w-4" />새 유닛</Button>
      </div>

      <div className="mt-6 grid gap-6 lg:grid-cols-[1fr_2fr]">
        <aside className="rounded-2xl border bg-card p-5">
          <div className="mb-3 text-sm font-semibold">내 유닛</div>
          <ul className="space-y-2 max-h-[70vh] overflow-auto">
            {(units.data ?? []).map(u => (
              <li key={u.id} className="rounded-lg border bg-paper p-3 text-sm">
                <div className="flex items-center justify-between">
                  <div>
                    <div className="font-medium">{u.title}</div>
                    <div className="text-xs text-muted-foreground mt-0.5">{u.subject ?? "-"} · {u.grade ?? "-"} · {u.semester ?? "-"}</div>
                  </div>
                  <div className="flex gap-1 text-xs">
                    <button className="hover:text-primary" onClick={() => loadEdit(u)}>편집</button>
                    <button className="hover:text-destructive" onClick={() => del.mutate(u.id)}>삭제</button>
                  </div>
                </div>
              </li>
            ))}
            {(units.data?.length ?? 0) === 0 && <li className="text-xs text-muted-foreground">아직 유닛이 없습니다.</li>}
          </ul>
        </aside>

        <section className="rounded-2xl border bg-card p-6 space-y-5">
          <div className="grid grid-cols-2 gap-3">
            <div className="col-span-2">
              <Label>단원명</Label>
              <Input className="mt-1" value={form.title} onChange={e => set("title", e.target.value)} placeholder="예) 시를 통해 본 우리 사회" />
            </div>
            <div>
              <Label>교과</Label>
              <Select value={form.subject} onValueChange={v => set("subject", v)}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>학년</Label>
              <Select value={form.grade} onValueChange={v => set("grade", v)}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{["1학년","2학년","3학년"].map(g => <SelectItem key={g} value={g}>{g}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>학기</Label>
              <Select value={form.semester} onValueChange={v => set("semester", v)}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SEMESTERS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>차시(시간)</Label>
              <Input className="mt-1" type="number" min={0} value={form.hours} onChange={e => set("hours", e.target.value)} />
            </div>
          </div>

          <div className="rounded-lg border border-dashed bg-accent/40 p-4">
            <div className="mb-2 flex items-center gap-2 text-sm font-semibold"><Sparkles className="h-4 w-4 text-primary" />AI 유닛 초안 생성</div>
            <Textarea
              placeholder="단원에 대한 간단한 메모/주제를 입력하세요"
              value={aiNote}
              onChange={e => setAiNote(e.target.value)}
              className="min-h-[60px]"
            />
            <Button size="sm" className="mt-2" onClick={() => ai.mutate()} disabled={ai.isPending}>
              <Sparkles className="h-4 w-4" />{ai.isPending ? "생성 중…" : "AI로 채우기"}
            </Button>
          </div>

          <div className="grid grid-cols-2 gap-3">
            <div>
              <Label>Key Concept</Label>
              <Input className="mt-1" value={form.key_concept} onChange={e => set("key_concept", e.target.value)} />
            </div>
            <div>
              <Label>Related Concepts</Label>
              <Input className="mt-1" value={form.related_concepts} onChange={e => set("related_concepts", e.target.value)} />
            </div>
            <div className="col-span-2">
              <Label>Global Context</Label>
              <Select value={form.global_context} onValueChange={v => set("global_context", v)}>
                <SelectTrigger className="mt-1"><SelectValue placeholder="선택하거나 자유 입력" /></SelectTrigger>
                <SelectContent>{GLOBAL_CONTEXTS.map(g => <SelectItem key={g} value={g}>{g}</SelectItem>)}</SelectContent>
              </Select>
              <Input className="mt-2" value={form.global_context} onChange={e => set("global_context", e.target.value)} placeholder="또는 직접 입력" />
            </div>
            <div className="col-span-2">
              <Label>Statement of Inquiry</Label>
              <Textarea className="mt-1 min-h-[70px]" value={form.statement_of_inquiry} onChange={e => set("statement_of_inquiry", e.target.value)} />
            </div>
            <div className="col-span-2">
              <Label>Inquiry Questions (F/C/D)</Label>
              <Textarea className="mt-1 min-h-[90px]" value={form.inquiry_questions} onChange={e => set("inquiry_questions", e.target.value)} placeholder="Factual: ... / Conceptual: ... / Debatable: ..." />
            </div>
            <div>
              <Label>ATL Skills</Label>
              <Textarea className="mt-1 min-h-[80px]" value={form.atl_skills} onChange={e => set("atl_skills", e.target.value)} />
            </div>
            <div>
              <Label>Learner Profile</Label>
              <Textarea className="mt-1 min-h-[80px]" value={form.learner_profile} onChange={e => set("learner_profile", e.target.value)} />
            </div>
            <div className="col-span-2">
              <div className="flex items-center justify-between">
                <Label>Summative Assessment 총괄평가</Label>
                <Button size="sm" variant="outline" onClick={() => sumAi.mutate()} disabled={sumAi.isPending}>
                  <Lightbulb className="h-4 w-4" />{sumAi.isPending ? "생성 중…" : "AI 아이디어"}
                </Button>
              </div>
              <Textarea className="mt-1 min-h-[120px]" value={form.summative} onChange={e => set("summative", e.target.value)} placeholder="총괄평가 과제 개요와 활용 Criterion(A–D)" />
            </div>
            <div className="col-span-2">
              <Label>차시별 학습 흐름 / 내용 요약</Label>
              <Textarea className="mt-1 min-h-[160px] font-serif" value={form.content_summary} onChange={e => set("content_summary", e.target.value)} />
            </div>
            <div className="col-span-2">
              <Label>수업 성찰 (Reflection)</Label>
              <Textarea className="mt-1 min-h-[100px]" value={form.reflection} onChange={e => set("reflection", e.target.value)} />
            </div>
          </div>

          <div className="flex flex-wrap justify-end gap-2">
            <Button variant="outline" onClick={() => downloadDoc("doc")} disabled={!form.title}>
              <Download className="h-4 w-4" />Word(.doc) 다운로드
            </Button>
            <Button variant="outline" onClick={() => downloadDoc("docx")} disabled={!form.title}>
              <Download className="h-4 w-4" />한글(.docx) 다운로드
            </Button>
            {form.id && <Button variant="ghost" onClick={() => setForm(emptyForm)}><Trash2 className="h-4 w-4" />취소</Button>}
            <Button onClick={() => save.mutate()} disabled={!form.title || save.isPending}>
              <Save className="h-4 w-4" />{form.id ? "수정 저장" : "저장"}
            </Button>
          </div>

        </section>
      </div>
    </main>
  );
}
```

---

## `src/routes/_authenticated/overview.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useMemo, useState } from "react";
import { toast } from "sonner";
import { listUnits, upsertUnit, deleteUnit } from "@/lib/units.functions";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogFooter, DialogTrigger } from "@/components/ui/dialog";
import { Plus, Pencil, Trash2, Download } from "lucide-react";

export const Route = createFileRoute("/_authenticated/overview")({
  component: OverviewPage,
});

const GRADES = ["MYP1", "MYP2", "MYP3", "MYP4", "MYP5"] as const;
const SUBJECTS = ["국어", "영어", "수학", "사회", "역사", "과학", "기술·가정", "정보", "도덕", "음악", "미술", "체육", "디자인"];

function OverviewPage() {
  const qc = useQueryClient();
  const fList = useServerFn(listUnits);
  const units = useQuery({ queryKey: ["units"], queryFn: () => fList() });
  const [grade, setGrade] = useState<string>("MYP3");

  const rows = useMemo(() => {
    return (units.data ?? [])
      .filter((u: any) => (u.grade ?? "") === grade)
      .sort((a: any, b: any) => (a.subject ?? "").localeCompare(b.subject ?? "") || (a.unit_no ?? "").localeCompare(b.unit_no ?? ""));
  }, [units.data, grade]);

  const exportCsv = () => {
    const headers = ["학년", "유닛No", "교과(담당교사)", "차시", "시간", "유닛명", "주요개념", "관련개념", "세계적 맥락", "평가기준", "Criterion", "ATL No", "총괄평가"];
    const lines = [headers.join(",")];
    for (const r of rows) {
      const cells = [
        grade,
        r.unit_no ?? "",
        `${r.subject ?? ""}${r.teachers ? `(${r.teachers})` : ""}`,
        r.sessions ?? "",
        r.hours ?? "",
        r.title ?? "",
        r.key_concept ?? "",
        r.related_concepts ?? "",
        r.global_context ?? "",
        r.evaluation_year ?? "",
        r.criteria_used ?? "",
        r.atl_numbers ?? "",
        r.summative ?? "",
      ].map((v) => `"${String(v).replace(/"/g, '""')}"`);
      lines.push(cells.join(","));
    }
    const blob = new Blob(["\uFEFF" + lines.join("\n")], { type: "text/csv;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `${grade}_overview.csv`;
    a.click();
    URL.revokeObjectURL(url);
  };

  return (
    <main className="mx-auto max-w-[1400px] px-6 py-10">
      <div className="flex flex-wrap items-end justify-between gap-3">
        <div>
          <h1 className="font-serif text-3xl font-bold">학년별 오버뷰</h1>
          <p className="mt-1 text-muted-foreground">교과별 유닛을 한눈에 정리하고 ATL/Criterion/총괄평가를 관리합니다.</p>
        </div>
        <div className="flex items-center gap-2">
          <Select value={grade} onValueChange={setGrade}>
            <SelectTrigger className="w-32"><SelectValue /></SelectTrigger>
            <SelectContent>{GRADES.map(g => <SelectItem key={g} value={g}>{g}</SelectItem>)}</SelectContent>
          </Select>
          <Button variant="outline" size="sm" onClick={exportCsv} disabled={rows.length === 0}>
            <Download className="h-4 w-4" />CSV
          </Button>
          <OverviewDialog grade={grade} onSaved={() => qc.invalidateQueries({ queryKey: ["units"] })} />
        </div>
      </div>

      <section className="mt-6 overflow-auto rounded-2xl border bg-card">
        <table className="w-full min-w-[1300px] text-xs">
          <thead className="bg-muted/60 text-left">
            <tr>
              <th className="px-2 py-2 w-14">학년</th>
              <th className="px-2 py-2 w-20">유닛No</th>
              <th className="px-2 py-2 w-40">교과(담당)</th>
              <th className="px-2 py-2 w-12">차시</th>
              <th className="px-2 py-2 w-14">시간</th>
              <th className="px-2 py-2 min-w-[160px]">유닛명</th>
              <th className="px-2 py-2 w-28">주요개념</th>
              <th className="px-2 py-2 min-w-[140px]">관련개념</th>
              <th className="px-2 py-2 w-32">세계적 맥락</th>
              <th className="px-2 py-2 w-16">평가기준</th>
              <th className="px-2 py-2 w-24">Criterion</th>
              <th className="px-2 py-2 w-20">ATL No</th>
              <th className="px-2 py-2 min-w-[180px]">총괄평가</th>
              <th className="px-2 py-2 w-20"></th>
            </tr>
          </thead>
          <tbody>
            {rows.map((r: any) => (
              <tr key={r.id} className="border-t align-top">
                <td className="px-2 py-2">{grade}</td>
                <td className="px-2 py-2 font-mono">{r.unit_no ?? "-"}</td>
                <td className="px-2 py-2"><div className="font-medium">{r.subject ?? "-"}</div><div className="text-muted-foreground">{r.teachers ?? ""}</div></td>
                <td className="px-2 py-2">{r.sessions ?? "-"}</td>
                <td className="px-2 py-2">{r.hours ?? "-"}</td>
                <td className="px-2 py-2 font-medium">{r.title}</td>
                <td className="px-2 py-2">{r.key_concept ?? "-"}</td>
                <td className="px-2 py-2">{r.related_concepts ?? "-"}</td>
                <td className="px-2 py-2">{r.global_context ?? "-"}</td>
                <td className="px-2 py-2">{r.evaluation_year ?? "-"}</td>
                <td className="px-2 py-2">{r.criteria_used ?? "-"}</td>
                <td className="px-2 py-2">{r.atl_numbers ?? "-"}</td>
                <td className="px-2 py-2 whitespace-pre-wrap">{r.summative ?? "-"}</td>
                <td className="px-2 py-2">
                  <div className="flex gap-1">
                    <OverviewDialog grade={grade} existing={r} onSaved={() => qc.invalidateQueries({ queryKey: ["units"] })} />
                    <DeleteBtn id={r.id} onDone={() => qc.invalidateQueries({ queryKey: ["units"] })} />
                  </div>
                </td>
              </tr>
            ))}
            {rows.length === 0 && (
              <tr><td colSpan={14} className="px-4 py-10 text-center text-muted-foreground">{grade} 유닛이 없습니다. 오른쪽 상단에서 추가하세요.</td></tr>
            )}
          </tbody>
        </table>
      </section>
    </main>
  );
}

function OverviewDialog({ grade, existing, onSaved }: { grade: string; existing?: any; onSaved: () => void }) {
  const [open, setOpen] = useState(false);
  const [f, setF] = useState<any>(existing ?? { grade, evaluation_year: "year 1" });
  const fn = useServerFn(upsertUnit);
  const mu = useMutation({
    mutationFn: () => fn({ data: {
      id: existing?.id,
      title: f.title ?? "",
      subject: f.subject || null,
      grade: f.grade || grade,
      unit_no: f.unit_no || null,
      teachers: f.teachers || null,
      sessions: f.sessions ? Number(f.sessions) : null,
      hours: f.hours ? Number(f.hours) : null,
      key_concept: f.key_concept || null,
      related_concepts: f.related_concepts || null,
      global_context: f.global_context || null,
      evaluation_year: f.evaluation_year || null,
      criteria_used: f.criteria_used || null,
      atl_numbers: f.atl_numbers || null,
      summative: f.summative || null,
    } }),
    onSuccess: () => { toast.success("저장되었습니다"); onSaved(); setOpen(false); },
    onError: (e: Error) => toast.error(e.message),
  });

  const upd = (k: string, v: any) => setF((p: any) => ({ ...p, [k]: v }));

  return (
    <Dialog open={open} onOpenChange={(o) => { setOpen(o); if (o) setF(existing ?? { grade, evaluation_year: "year 1" }); }}>
      <DialogTrigger asChild>
        {existing
          ? <Button size="icon" variant="ghost"><Pencil className="h-4 w-4" /></Button>
          : <Button size="sm"><Plus className="h-4 w-4" />유닛 추가</Button>}
      </DialogTrigger>
      <DialogContent className="max-w-3xl">
        <DialogHeader><DialogTitle>{grade} 오버뷰 · {existing ? "수정" : "추가"}</DialogTitle></DialogHeader>
        <div className="grid max-h-[70vh] grid-cols-2 gap-3 overflow-auto pr-1">
          <Field label="유닛No (예: Y1U1)"><Input value={f.unit_no ?? ""} onChange={(e) => upd("unit_no", e.target.value)} /></Field>
          <Field label="교과">
            <Select value={f.subject ?? ""} onValueChange={(v) => upd("subject", v)}>
              <SelectTrigger><SelectValue placeholder="선택" /></SelectTrigger>
              <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
            </Select>
          </Field>
          <Field label="담당교사"><Input value={f.teachers ?? ""} onChange={(e) => upd("teachers", e.target.value)} placeholder="예: 홍길동, 김교사" /></Field>
          <Field label="유닛명"><Input value={f.title ?? ""} onChange={(e) => upd("title", e.target.value)} /></Field>
          <Field label="차시"><Input type="number" value={f.sessions ?? ""} onChange={(e) => upd("sessions", e.target.value)} /></Field>
          <Field label="시간"><Input type="number" value={f.hours ?? ""} onChange={(e) => upd("hours", e.target.value)} /></Field>
          <Field label="주요개념"><Input value={f.key_concept ?? ""} onChange={(e) => upd("key_concept", e.target.value)} /></Field>
          <Field label="관련개념 (콤마로 구분)"><Input value={f.related_concepts ?? ""} onChange={(e) => upd("related_concepts", e.target.value)} /></Field>
          <Field label="세계적 맥락"><Input value={f.global_context ?? ""} onChange={(e) => upd("global_context", e.target.value)} /></Field>
          <Field label="평가기준">
            <Select value={f.evaluation_year ?? ""} onValueChange={(v) => upd("evaluation_year", v)}>
              <SelectTrigger><SelectValue placeholder="선택" /></SelectTrigger>
              <SelectContent>
                <SelectItem value="year 1">year 1</SelectItem>
                <SelectItem value="year 3">year 3</SelectItem>
                <SelectItem value="year 5">year 5</SelectItem>
              </SelectContent>
            </Select>
          </Field>
          <Field label="Criterion (예: A,B,D)"><Input value={f.criteria_used ?? ""} onChange={(e) => upd("criteria_used", e.target.value)} /></Field>
          <Field label="명시적 ATL No"><Input value={f.atl_numbers ?? ""} onChange={(e) => upd("atl_numbers", e.target.value)} placeholder="예: 1, 5, 12" /></Field>
          <div className="col-span-2"><Field label="총괄평가"><Textarea rows={3} value={f.summative ?? ""} onChange={(e) => upd("summative", e.target.value)} /></Field></div>
        </div>
        <DialogFooter><Button onClick={() => mu.mutate()} disabled={!f.title || mu.isPending}>저장</Button></DialogFooter>
      </DialogContent>
    </Dialog>
  );
}

function Field({ label, children }: { label: string; children: React.ReactNode }) {
  return <div><Label className="text-xs">{label}</Label>{children}</div>;
}

function DeleteBtn({ id, onDone }: { id: string; onDone: () => void }) {
  const fn = useServerFn(deleteUnit);
  const mu = useMutation({
    mutationFn: () => fn({ data: { id } }),
    onSuccess: () => { toast.success("삭제됨"); onDone(); },
    onError: (e: Error) => toast.error(e.message),
  });
  return <Button size="icon" variant="ghost" onClick={() => { if (confirm("삭제할까요?")) mu.mutate(); }}><Trash2 className="h-4 w-4 text-destructive" /></Button>;
}
```

---

## `src/routes/_authenticated/assessments.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useState } from "react";
import { toast } from "sonner";
import { listPlans, upsertPlan, deletePlan } from "@/lib/units.functions";
import { listUnits } from "@/lib/units.functions";
import { generateText } from "@/lib/ai.functions";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Checkbox } from "@/components/ui/checkbox";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { SUBJECTS, SEMESTERS } from "@/lib/constants";
import { Sparkles, Save, Trash2, Plus, FileText } from "lucide-react";

export const Route = createFileRoute("/_authenticated/assessments")({
  component: AssessmentsPage,
});

const CRITS = ["A", "B", "C", "D"] as const;

type Form = {
  id?: string;
  unit_id: string;
  title: string;
  subject: string;
  semester: string;
  task_description: string;
  criteria: Record<string, boolean>;
  rubric: Record<string, any>;
};

const empty: Form = { unit_id: "", title: "", subject: "국어", semester: "1학기", task_description: "", criteria: { A: true, B: true, C: true, D: true }, rubric: {} };

function AssessmentsPage() {
  const qc = useQueryClient();
  const fList = useServerFn(listPlans);
  const fUnits = useServerFn(listUnits);
  const plans = useQuery({ queryKey: ["plans"], queryFn: () => fList() });
  const units = useQuery({ queryKey: ["units"], queryFn: () => fUnits() });
  const [form, setForm] = useState<Form>(empty);

  const set = <K extends keyof Form>(k: K, v: Form[K]) => setForm(f => ({ ...f, [k]: v }));

  const saveFn = useServerFn(upsertPlan);
  const save = useMutation({
    mutationFn: () => saveFn({
      data: {
        id: form.id,
        unit_id: form.unit_id || null,
        title: form.title,
        subject: form.subject || null,
        semester: form.semester || null,
        task_description: form.task_description || null,
        criteria: form.criteria,
        rubric: form.rubric,
      },
    }),
    onSuccess: () => { toast.success("저장되었습니다"); qc.invalidateQueries({ queryKey: ["plans"] }); },
    onError: (e: Error) => toast.error(e.message),
  });

  const delFn = useServerFn(deletePlan);
  const del = useMutation({
    mutationFn: (id: string) => delFn({ data: { id } }),
    onSuccess: () => { toast.success("삭제됨"); qc.invalidateQueries({ queryKey: ["plans"] }); setForm(empty); },
  });

  const aiFn = useServerFn(generateText);
  const aiTask = useMutation({
    mutationFn: () => aiFn({
      data: {
        mode: "assessment_plan",
        subject: form.subject,
        input: `과제명: ${form.title || "(미정)"}\n사용 Criterion: ${Object.keys(form.criteria).filter(k => form.criteria[k]).join(", ")}\n메모: ${form.task_description || "(없음)"}`,
      },
    }),
    onSuccess: r => { set("task_description", r.text); toast.success("AI가 작성"); },
    onError: (e: Error) => toast.error(e.message),
  });

  const aiRubric = useMutation({
    mutationFn: () => aiFn({
      data: {
        mode: "rubric",
        subject: form.subject,
        input: `교과: ${form.subject}\n과제: ${form.title}\n과제 설명: ${form.task_description}\n포함할 Criterion: ${Object.keys(form.criteria).filter(k => form.criteria[k]).join(", ")}`,
      },
    }),
    onSuccess: r => {
      try {
        const cleaned = r.text.replace(/```json|```/g, "").trim();
        const parsed = JSON.parse(cleaned);
        set("rubric", parsed);
        toast.success("루브릭 생성 완료");
      } catch {
        toast.error("루브릭 파싱 실패 - 다시 시도해주세요");
      }
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const loadEdit = (p: any) => setForm({
    id: p.id, unit_id: p.unit_id ?? "", title: p.title, subject: p.subject ?? "국어",
    semester: p.semester ?? "1학기", task_description: p.task_description ?? "",
    criteria: p.criteria ?? {}, rubric: p.rubric ?? {},
  });

  const exportText = () => {
    const lines: string[] = [];
    lines.push(`# ${form.title}`);
    lines.push(`교과: ${form.subject} · 학기: ${form.semester}`);
    lines.push("");
    lines.push("## 과제 설명");
    lines.push(form.task_description || "-");
    lines.push("");
    lines.push("## 평가 기준 루브릭");
    for (const k of CRITS) {
      const r = (form.rubric as any)?.[k];
      if (!r) continue;
      lines.push(`### Criterion ${k}${r.name ? ` — ${r.name}` : ""}`);
      for (const lv of r.levels ?? []) lines.push(`- **${lv.band}**: ${lv.descriptor}`);
      lines.push("");
    }
    navigator.clipboard.writeText(lines.join("\n"));
    toast.success("평가계획서를 클립보드에 복사했습니다");
  };

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="font-serif text-3xl font-bold">평가계획서 & 루브릭</h1>
          <p className="mt-1 text-muted-foreground">MYP Criteria 기반 평가 과제와 루브릭을 작성합니다.</p>
        </div>
        <Button variant="outline" onClick={() => setForm(empty)}><Plus className="h-4 w-4" />새 평가</Button>
      </div>

      <div className="mt-6 grid gap-6 lg:grid-cols-[1fr_2fr]">
        <aside className="rounded-2xl border bg-card p-5">
          <div className="mb-3 text-sm font-semibold">내 평가계획</div>
          <ul className="space-y-2 max-h-[70vh] overflow-auto">
            {(plans.data ?? []).map(p => (
              <li key={p.id} className="rounded-lg border bg-paper p-3 text-sm">
                <div className="flex items-center justify-between">
                  <div>
                    <div className="font-medium">{p.title}</div>
                    <div className="text-xs text-muted-foreground mt-0.5">{p.subject ?? "-"} · {p.semester ?? "-"}</div>
                  </div>
                  <div className="flex gap-1 text-xs">
                    <button className="hover:text-primary" onClick={() => loadEdit(p)}>편집</button>
                    <button className="hover:text-destructive" onClick={() => del.mutate(p.id)}>삭제</button>
                  </div>
                </div>
              </li>
            ))}
            {(plans.data?.length ?? 0) === 0 && <li className="text-xs text-muted-foreground">평가계획이 없습니다.</li>}
          </ul>
        </aside>

        <section className="rounded-2xl border bg-card p-6 space-y-5">
          <div className="grid grid-cols-2 gap-3">
            <div className="col-span-2">
              <Label>과제명</Label>
              <Input className="mt-1" value={form.title} onChange={e => set("title", e.target.value)} placeholder="예) 시 창작 프로젝트 - Summative" />
            </div>
            <div>
              <Label>연결 유닛</Label>
              <Select value={form.unit_id} onValueChange={v => set("unit_id", v)}>
                <SelectTrigger className="mt-1"><SelectValue placeholder="유닛 선택(선택)" /></SelectTrigger>
                <SelectContent>{(units.data ?? []).map(u => <SelectItem key={u.id} value={u.id}>{u.title}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>교과</Label>
              <Select value={form.subject} onValueChange={v => set("subject", v)}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
            <div>
              <Label>학기</Label>
              <Select value={form.semester} onValueChange={v => set("semester", v)}>
                <SelectTrigger className="mt-1"><SelectValue /></SelectTrigger>
                <SelectContent>{SEMESTERS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
              </Select>
            </div>
          </div>

          <div>
            <Label>사용 Criterion</Label>
            <div className="mt-2 flex gap-4">
              {CRITS.map(k => (
                <label key={k} className="flex items-center gap-2 text-sm">
                  <Checkbox checked={!!form.criteria[k]} onCheckedChange={(v) => set("criteria", { ...form.criteria, [k]: !!v })} />
                  Criterion {k}
                </label>
              ))}
            </div>
          </div>

          <div>
            <div className="flex items-center justify-between">
              <Label>과제 설명</Label>
              <Button size="sm" variant="secondary" onClick={() => aiTask.mutate()} disabled={aiTask.isPending}>
                <Sparkles className="h-4 w-4" />AI 과제 생성
              </Button>
            </div>
            <Textarea className="mt-1 min-h-[140px] font-serif" value={form.task_description} onChange={e => set("task_description", e.target.value)} />
          </div>

          <div>
            <div className="flex items-center justify-between">
              <Label>루브릭</Label>
              <Button size="sm" variant="secondary" onClick={() => aiRubric.mutate()} disabled={aiRubric.isPending || !form.task_description}>
                <Sparkles className="h-4 w-4" />AI 루브릭 생성
              </Button>
            </div>
            <div className="mt-2 space-y-3">
              {CRITS.filter(k => form.criteria[k]).map(k => {
                const r = (form.rubric as any)?.[k];
                return (
                  <div key={k} className="rounded-lg border bg-paper p-3">
                    <div className="text-sm font-semibold">Criterion {k}{r?.name ? ` — ${r.name}` : ""}</div>
                    {r?.levels?.length ? (
                      <ul className="mt-2 space-y-1 text-sm">
                        {r.levels.map((lv: any, i: number) => (
                          <li key={i}><span className="font-medium text-primary">{lv.band}</span> · {lv.descriptor}</li>
                        ))}
                      </ul>
                    ) : (
                      <p className="mt-1 text-xs text-muted-foreground">아직 루브릭이 없습니다. AI 생성 버튼을 눌러보세요.</p>
                    )}
                  </div>
                );
              })}
            </div>
          </div>

          <div className="flex justify-end gap-2">
            <Button variant="outline" onClick={exportText} disabled={!form.title}><FileText className="h-4 w-4" />복사(.md)</Button>
            {form.id && <Button variant="ghost" onClick={() => setForm(empty)}><Trash2 className="h-4 w-4" />취소</Button>}
            <Button onClick={() => save.mutate()} disabled={!form.title || save.isPending}>
              <Save className="h-4 w-4" />{form.id ? "수정 저장" : "저장"}
            </Button>
          </div>
        </section>
      </div>
    </main>
  );
}
```

---

## `src/routes/_authenticated/bulk.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useMutation, useQuery } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { useState } from "react";
import { toast } from "sonner";
import { listStudents } from "@/lib/data.functions";
import { generateText } from "@/lib/ai.functions";
import { Button } from "@/components/ui/button";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { SUBJECTS } from "@/lib/constants";
import { Sparkles, Copy } from "lucide-react";

export const Route = createFileRoute("/_authenticated/bulk")({
  component: BulkPage,
});

type Row = { studentId: string; draft: string; polished: string };

function BulkPage() {
  const fStudents = useServerFn(listStudents);
  const students = useQuery({ queryKey: ["students"], queryFn: () => fStudents() });
  const [subject, setSubject] = useState("국어");
  const [rows, setRows] = useState<Row[]>([{ studentId: "", draft: "", polished: "" }]);

  const aiFn = useServerFn(generateText);
  const ai = useMutation({
    mutationFn: async () => {
      const drafts = rows.filter(r => r.draft.trim());
      if (!drafts.length) throw new Error("초안을 1개 이상 입력해주세요");
      const input = drafts.map((r, i) => `[${i + 1}]\n${r.draft}`).join("\n---\n");
      const res = await aiFn({ data: { mode: "bulk_polish", subject, input } });
      return { drafts, text: res.text };
    },
    onSuccess: ({ drafts, text }) => {
      const parts = text.split(/\n?---\n?/).map(s => s.replace(/^\[\d+\]\s*/, "").trim());
      const next = [...rows];
      drafts.forEach((r, i) => {
        const idx = rows.indexOf(r);
        if (idx >= 0 && parts[i]) next[idx] = { ...next[idx], polished: parts[i] };
      });
      setRows(next);
      toast.success("일괄 다듬기 완료");
    },
    onError: (e: Error) => toast.error(e.message),
  });

  const addRow = () => setRows(r => [...r, { studentId: "", draft: "", polished: "" }]);
  const update = (i: number, patch: Partial<Row>) => setRows(r => r.map((x, idx) => idx === i ? { ...x, ...patch } : x));
  const remove = (i: number) => setRows(r => r.filter((_, idx) => idx !== i));

  return (
    <main className="mx-auto max-w-7xl px-6 py-10">
      <h1 className="font-serif text-3xl font-bold">일괄 AI 다듬기</h1>
      <p className="mt-1 text-muted-foreground">여러 학생의 초안을 한 번에 다듬어 결과를 비교·복사합니다. (창체/진로/세특 모두 사용 가능)</p>

      <div className="mt-6 rounded-2xl border bg-card p-5">
        <div className="flex items-end gap-3">
          <div>
            <Label>교과(가이드 참조용)</Label>
            <Select value={subject} onValueChange={setSubject}>
              <SelectTrigger className="mt-1 w-48"><SelectValue /></SelectTrigger>
              <SelectContent>{SUBJECTS.map(s => <SelectItem key={s} value={s}>{s}</SelectItem>)}</SelectContent>
            </Select>
          </div>
          <Button onClick={() => ai.mutate()} disabled={ai.isPending}>
            <Sparkles className="h-4 w-4" />{ai.isPending ? "다듬는 중…" : "모두 다듬기"}
          </Button>
          <Button variant="outline" onClick={addRow}>+ 학생 추가</Button>
        </div>
      </div>

      <div className="mt-6 space-y-4">
        {rows.map((r, i) => (
          <div key={i} className="rounded-2xl border bg-card p-5">
            <div className="flex items-center justify-between mb-3">
              <Select value={r.studentId} onValueChange={v => update(i, { studentId: v })}>
                <SelectTrigger className="w-64"><SelectValue placeholder={`학생 ${i + 1}`} /></SelectTrigger>
                <SelectContent>
                  {(students.data ?? []).map(s => (
                    <SelectItem key={s.id} value={s.id}>{s.number ? `${s.number}번 ` : ""}{s.name}</SelectItem>
                  ))}
                </SelectContent>
              </Select>
              <button onClick={() => remove(i)} className="text-xs text-muted-foreground hover:text-destructive">제거</button>
            </div>
            <div className="grid gap-3 md:grid-cols-2">
              <div>
                <Label className="text-xs">초안</Label>
                <Textarea className="mt-1 min-h-[140px]" value={r.draft} onChange={e => update(i, { draft: e.target.value })} placeholder="키워드 또는 초안 문장을 입력하세요" />
              </div>
              <div>
                <div className="flex items-center justify-between">
                  <Label className="text-xs">다듬은 결과</Label>
                  {r.polished && (
                    <button onClick={() => { navigator.clipboard.writeText(r.polished); toast.success("복사됨"); }} className="text-xs inline-flex items-center gap-1 hover:text-primary">
                      <Copy className="h-3 w-3" />복사
                    </button>
                  )}
                </div>
                <Textarea className="mt-1 min-h-[140px] font-serif bg-paper" value={r.polished} onChange={e => update(i, { polished: e.target.value })} placeholder="AI 결과가 여기 표시됩니다" />
              </div>
            </div>
          </div>
        ))}
      </div>
    </main>
  );
}
```

---

## `src/lib/ai.functions.ts`

```ts
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";
import { requireSupabaseAuth } from "@/integrations/supabase/auth-middleware";
import { findGuide, guidePromptSnippet } from "@/lib/subject-guides";

const MODES = {
  generate: "다음 키워드/메모를 바탕으로 한국 중학교 생활기록부에 그대로 사용할 수 있는 정제된 서술형 문장을 작성해주세요. 학생의 구체적 활동·노력·성장을 드러내고, 평가 문구는 객관적·교육적 어조로 작성합니다. 3~6문장, '~함.', '~임.' 형태의 개조식 종결로 작성합니다.",
  polish: "다음 생활기록부 초안을 자연스럽고 교육적인 어조로 다듬어 주세요. 의미는 유지하되 중복·어색한 표현을 정리하고, '~함.', '~임.' 종결을 유지합니다.",
  shorten: "다음 생활기록부 문장을 의미는 유지하되 분량을 줄여 핵심만 압축해 주세요. '~함.', '~임.' 종결 유지.",
  feedback: "다음 메모를 바탕으로 학생에게 직접 전달하는 따뜻하고 구체적인 피드백 문장을 작성해주세요. 강점·개선점·격려를 균형있게 담아 3~5문장으로.",
  myp_comment: "다음 MYP Criteria 점수와 메모를 바탕으로, 학부모/학생용 코멘트를 작성해주세요. 각 Criterion의 의미를 가볍게 풀어 설명하고 학생의 다음 학습 단계를 한 문장 제시.",
  unit_plan: "다음 메모를 바탕으로 IB MYP 유닛 플래너 초안을 작성해주세요. 다음 항목을 마크다운 헤더(##)로 구분해 작성: Key Concept, Related Concepts, Global Context, Statement of Inquiry, Inquiry Questions(Factual/Conceptual/Debatable 각 1개), ATL Skills, Learner Profile, 차시별 학습 흐름 개요. 한국 중학교 교과 맥락에 맞춰 작성.",
  assessment_plan: "다음 유닛/과제 메모를 바탕으로 평가 과제(Summative Task) 설명을 작성해주세요. 학생이 수행할 활동, 산출물, 평가 기준 Criterion A–D 중 어떤 것을 활용하는지, 수행 조건과 분량을 포함. 5~8문장.",
  rubric: "다음 정보를 바탕으로 MYP Criterion 루브릭을 JSON으로 작성해주세요. 형식: {\"A\":{\"name\":\"...\",\"levels\":[{\"band\":\"7-8\",\"descriptor\":\"...\"},{\"band\":\"5-6\",\"descriptor\":\"...\"},{\"band\":\"3-4\",\"descriptor\":\"...\"},{\"band\":\"1-2\",\"descriptor\":\"...\"}]}, ...} 요청된 Criterion만 포함. JSON만 출력하고 다른 설명 금지.",
  bulk_polish: "다음은 여러 학생의 생활기록부 초안입니다. 각 초안을 '---'로 구분된 입력 순서대로 다듬어 동일하게 '---'로 구분해 출력하세요. 의미 유지, '~함.', '~임.' 종결, 학생별 개별성 유지.",
} as const;

export const generateText = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    mode: z.enum(["generate", "polish", "shorten", "feedback", "myp_comment", "unit_plan", "assessment_plan", "rubric", "bulk_polish"]),
    subject: z.string().max(40).optional(),
    input: z.string().min(1).max(20000),
  }).parse(d))
  .handler(async ({ data }) => {
    const apiKey = process.env.LOVABLE_API_KEY;
    if (!apiKey) throw new Error("AI 키가 설정되지 않았습니다.");

    const guide = findGuide(data.subject);
    const guideContext = guide ? `\n\n${guidePromptSnippet(guide)}` : "";
    const sys = `당신은 한국 중학교 교사의 생활기록부·MYP 수업 설계를 돕는 전문 보조 교사입니다. ${data.subject ? `교과: ${data.subject}.` : ""} ${MODES[data.mode]}${guideContext}`;

    const res = await fetch("https://ai.gateway.lovable.dev/v1/chat/completions", {
      method: "POST",
      headers: { Authorization: `Bearer ${apiKey}`, "Content-Type": "application/json" },
      body: JSON.stringify({
        model: "google/gemini-2.5-flash",
        messages: [
          { role: "system", content: sys },
          { role: "user", content: data.input },
        ],
      }),
    });

    if (res.status === 429) throw new Error("AI 요청이 너무 많습니다. 잠시 후 다시 시도해주세요.");
    if (res.status === 402) throw new Error("AI 사용량 한도를 초과했습니다. 설정에서 크레딧을 충전해주세요.");
    if (!res.ok) throw new Error(`AI 오류: ${res.status}`);

    const json = await res.json();
    const text: string = json.choices?.[0]?.message?.content ?? "";
    return { text };
  });
```

---

## `src/lib/data.functions.ts`

```ts
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";
import { requireSupabaseAuth } from "@/integrations/supabase/auth-middleware";

// ---------- Classes ----------
export const listClasses = createServerFn({ method: "GET" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const { data, error } = await context.supabase
      .from("classes").select("*").order("created_at", { ascending: false });
    if (error) throw new Error(error.message);
    return data ?? [];
  });

export const upsertClass = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    id: z.string().uuid().optional(),
    name: z.string().min(1).max(80),
    grade: z.string().max(20).optional().nullable(),
    year: z.number().int().min(2000).max(2100).optional().nullable(),
  }).parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("classes").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("classes").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deleteClass = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("classes").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });

// ---------- Students ----------
export const listStudents = createServerFn({ method: "GET" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const { data, error } = await context.supabase
      .from("students").select("*").order("number", { ascending: true, nullsFirst: false });
    if (error) throw new Error(error.message);
    return data ?? [];
  });

export const upsertStudent = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    id: z.string().uuid().optional(),
    class_id: z.string().uuid().nullable().optional(),
    number: z.number().int().min(1).max(100).nullable().optional(),
    name: z.string().min(1).max(40),
    notes: z.string().max(500).optional().nullable(),
  }).parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("students").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("students").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deleteStudent = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("students").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });

// ---------- Records ----------
export const listRecords = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ student_id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { data: rows, error } = await context.supabase
      .from("records").select("*").eq("student_id", data.student_id)
      .order("updated_at", { ascending: false });
    if (error) throw new Error(error.message);
    return rows ?? [];
  });

export const upsertRecord = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    id: z.string().uuid().optional(),
    student_id: z.string().uuid(),
    category: z.string().min(1).max(40),
    subject: z.string().max(40).optional().nullable(),
    semester: z.string().max(20).optional().nullable(),
    content: z.string().max(20000),
  }).parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("records").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("records").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deleteRecord = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("records").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });

// ---------- MYP ----------
export const listMyp = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ student_id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { data: rows, error } = await context.supabase
      .from("myp_assessments").select("*").eq("student_id", data.student_id)
      .order("subject");
    if (error) throw new Error(error.message);
    return rows ?? [];
  });

export const upsertMyp = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    id: z.string().uuid().optional(),
    student_id: z.string().uuid(),
    subject: z.string().min(1).max(40),
    semester: z.string().max(20).optional().nullable(),
    criterion_a: z.number().int().min(0).max(8).nullable().optional(),
    criterion_b: z.number().int().min(0).max(8).nullable().optional(),
    criterion_c: z.number().int().min(0).max(8).nullable().optional(),
    criterion_d: z.number().int().min(0).max(8).nullable().optional(),
    comment: z.string().max(4000).optional().nullable(),
  }).parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("myp_assessments").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("myp_assessments").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deleteMyp = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("myp_assessments").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });

// ---------- Bulk students ----------
export const bulkUpsertStudents = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({
    class_id: z.string().uuid().nullable().optional(),
    students: z.array(z.object({
      number: z.number().int().min(1).max(100).nullable().optional(),
      name: z.string().min(1).max(40),
      notes: z.string().max(500).optional().nullable(),
    })).min(1).max(200),
  }).parse(d))
  .handler(async ({ data, context }) => {
    const rows = data.students.map(s => ({ ...s, class_id: data.class_id ?? null, teacher_id: context.userId }));
    const { data: out, error } = await context.supabase.from("students").insert(rows).select();
    if (error) throw new Error(error.message);
    return { count: out?.length ?? 0 };
  });
```

---

## `src/lib/units.functions.ts`

```ts
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";
import { requireSupabaseAuth } from "@/integrations/supabase/auth-middleware";

const UnitSchema = z.object({
  id: z.string().uuid().optional(),
  title: z.string().min(1).max(200),
  subject: z.string().max(40).nullable().optional(),
  grade: z.string().max(20).nullable().optional(),
  semester: z.string().max(20).nullable().optional(),
  hours: z.number().int().min(0).max(200).nullable().optional(),
  key_concept: z.string().max(200).nullable().optional(),
  related_concepts: z.string().max(500).nullable().optional(),
  global_context: z.string().max(300).nullable().optional(),
  statement_of_inquiry: z.string().max(1000).nullable().optional(),
  inquiry_questions: z.string().max(2000).nullable().optional(),
  atl_skills: z.string().max(1000).nullable().optional(),
  learner_profile: z.string().max(500).nullable().optional(),
  content_summary: z.string().max(8000).nullable().optional(),
  reflection: z.string().max(4000).nullable().optional(),
  unit_no: z.string().max(20).nullable().optional(),
  teachers: z.string().max(200).nullable().optional(),
  sessions: z.number().int().min(0).max(500).nullable().optional(),
  evaluation_year: z.string().max(20).nullable().optional(),
  criteria_used: z.string().max(40).nullable().optional(),
  atl_numbers: z.string().max(200).nullable().optional(),
  summative: z.string().max(2000).nullable().optional(),
});

export const listUnits = createServerFn({ method: "GET" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const { data, error } = await context.supabase
      .from("units").select("*").order("updated_at", { ascending: false });
    if (error) throw new Error(error.message);
    return data ?? [];
  });

export const upsertUnit = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => UnitSchema.parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("units").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("units").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deleteUnit = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("units").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });

// ---------- Assessment plans ----------
const PlanSchema = z.object({
  id: z.string().uuid().optional(),
  unit_id: z.string().uuid().nullable().optional(),
  title: z.string().min(1).max(200),
  subject: z.string().max(40).nullable().optional(),
  semester: z.string().max(20).nullable().optional(),
  task_description: z.string().max(8000).nullable().optional(),
  criteria: z.record(z.string(), z.boolean()).default({}),
  rubric: z.record(z.string(), z.any()).default({}),
});

export const listPlans = createServerFn({ method: "GET" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const { data, error } = await context.supabase
      .from("assessment_plans").select("*").order("updated_at", { ascending: false });
    if (error) throw new Error(error.message);
    return data ?? [];
  });

export const upsertPlan = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => PlanSchema.parse(d))
  .handler(async ({ data, context }) => {
    const row = { ...data, teacher_id: context.userId };
    const { data: out, error } = data.id
      ? await context.supabase.from("assessment_plans").update(row).eq("id", data.id).select().single()
      : await context.supabase.from("assessment_plans").insert(row).select().single();
    if (error) throw new Error(error.message);
    return out;
  });

export const deletePlan = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator((d) => z.object({ id: z.string().uuid() }).parse(d))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("assessment_plans").delete().eq("id", data.id);
    if (error) throw new Error(error.message);
    return { ok: true };
  });
```

---

## `src/lib/constants.ts`

```ts
export const SUBJECTS = [
  "국어", "영어", "수학", "사회", "역사", "과학",
  "기술·가정", "정보", "도덕", "음악", "미술", "체육",
  "진로와 직업", "자유학기", "기타",
] as const;

export const CATEGORIES = [
  { id: "교과세특", label: "교과 세부능력 및 특기사항" },
  { id: "창체", label: "창의적 체험활동" },
  { id: "행특", label: "행동특성 및 종합의견" },
  { id: "피드백", label: "학생 피드백" },
  { id: "유닛플랜", label: "MYP 유닛/오버뷰 메모" },
  { id: "기타", label: "기타" },
] as const;

export const SEMESTERS = ["1학기", "2학기", "연간"] as const;

export const MYP_CRITERIA = [
  { key: "criterion_a" as const, label: "Criterion A" },
  { key: "criterion_b" as const, label: "Criterion B" },
  { key: "criterion_c" as const, label: "Criterion C" },
  { key: "criterion_d" as const, label: "Criterion D" },
];

export function byteLength(str: string): number {
  // 생기부는 보통 한글 1자 = 3byte (UTF-8 기준 계산)
  return new TextEncoder().encode(str).length;
}
```

---

## `src/lib/subject-guides.ts`

```ts
// MYP 교과군 가이드 요약 (공식 IB MYP 가이드 발췌·정리)
// AI 문장 생성/다듬기 시 system 프롬프트에 자동 주입됩니다.

export type SubjectGuide = {
  group: string; // MYP 교과군 명
  aliases: string[]; // 국내 교과명 매핑
  aims: string[]; // 목적
  objectives: { code: "A" | "B" | "C" | "D"; title: string; desc: string }[];
  keyConcepts: string[];
  relatedConcepts: string[];
};

export const SUBJECT_GUIDES: SubjectGuide[] = [
  {
    group: "언어와 문학",
    aliases: ["국어", "언어와 문학", "Language and Literature"],
    aims: [
      "다양한 문화·역사적 맥락에서 언어를 사용·해석·창작하는 능력 함양",
      "비판적·창의적·개인적 텍스트 분석 능력 개발",
      "언어를 통한 자기 표현과 협력적 의사소통",
      "평생 독서·쓰기 습관 형성",
    ],
    objectives: [
      { code: "A", title: "분석하기 (Analysing)", desc: "텍스트의 내용·맥락·언어·구조·기법·문체를 분석하고 작가의 선택이 의미에 미치는 영향을 해석" },
      { code: "B", title: "구성하기 (Organizing)", desc: "아이디어를 논리적으로 구성하고 장르·목적에 맞는 형식, 문단·전환, 참고문헌 활용" },
      { code: "C", title: "텍스트 생산하기 (Producing text)", desc: "창의적·개인적 참여를 통해 새로운 통찰·상상력·관점을 담은 텍스트 창작" },
      { code: "D", title: "언어 사용하기 (Using language)", desc: "맥락·목적·청중에 적합한 어휘·문법·관용 표현 정확하게 사용" },
    ],
    keyConcepts: ["의사소통", "연결성", "창의성", "관점"],
    relatedConcepts: ["청중 의식", "성격", "맥락", "장르", "관점", "목적", "구조", "문체", "주제", "어조", "환경", "자아 표현"],
  },
  {
    group: "언어 습득 (영어)",
    aliases: ["영어", "언어습득", "Language Acquisition"],
    aims: [
      "추가 언어를 다양한 맥락과 목적에서 사용",
      "다른 문화에 대한 이해·호기심·존중",
      "구두·시각·문어 의사소통의 자신감 개발",
      "평생 언어 학습 습관 형성",
    ],
    objectives: [
      { code: "A", title: "구두 텍스트 듣기 (Listening)", desc: "표·맥락·메시지·관습을 다양한 구두 멀티모달 텍스트에서 이해" },
      { code: "B", title: "시각·문어 텍스트 읽기 (Reading)", desc: "표·맥락·메시지·관습을 다양한 시각·문어 멀티모달 텍스트에서 이해" },
      { code: "C", title: "말하기 (Speaking)", desc: "다양한 맥락·목적에 맞게 구두로 의사소통" },
      { code: "D", title: "쓰기 (Writing)", desc: "다양한 맥락·목적에 맞게 시각적·문어적으로 의사소통" },
    ],
    keyConcepts: ["의사소통", "연결성", "창의성", "문화"],
    relatedConcepts: ["청중", "맥락", "관습", "공감", "기능", "관용 표현", "의미", "메시지", "패턴", "목적", "구조", "단어 선택"],
  },
  {
    group: "개인과 사회",
    aliases: ["사회", "역사", "도덕", "개인과 사회", "Individuals and Societies"],
    aims: [
      "인간 경험과 행동의 본질·다양성 이해",
      "지역·국가·세계 사회의 상호 연결성 인식",
      "탐구를 통한 비판적 사고와 학문적 진실성 함양",
      "정보에 근거한 책임감 있는 시민 의식 발달",
    ],
    objectives: [
      { code: "A", title: "지식과 이해 (Knowing and understanding)", desc: "주요·관련 개념과 용어를 사용해 학문의 내용·맥락을 설명" },
      { code: "B", title: "조사하기 (Investigating)", desc: "탐구 질문·실행 계획 수립, 자료 수집·기록, 조사 과정 평가" },
      { code: "C", title: "의사소통하기 (Communicating)", desc: "적절한 형식·구조·문서화 관습으로 정보·아이디어를 효과적으로 전달" },
      { code: "D", title: "비판적으로 사고하기 (Thinking critically)", desc: "개념·이슈·모델·주장을 분석·평가, 다양한 관점·함의를 인식" },
    ],
    keyConcepts: ["변화", "세계적 상호작용", "체계", "시간·장소·공간"],
    relatedConcepts: ["인과", "문화", "관점", "정체성", "권력", "지속가능성", "혁신", "자원", "이념", "통치", "협력", "불평등"],
  },
  {
    group: "수학",
    aliases: ["수학", "Mathematics"],
    aims: [
      "수학의 유용성·강력함·아름다움을 인식하고 즐김",
      "패턴·구조를 인식하고 일반화·정당화하는 능력",
      "실제 맥락에서 수학적 모델링을 통한 문제 해결",
      "수학을 정확하게 의사소통",
    ],
    objectives: [
      { code: "A", title: "지식과 이해 (Knowing and understanding)", desc: "익숙한·낯선 상황에서 적절한 수학적 표기·용어 선택, 정확한 계산·문제 해결" },
      { code: "B", title: "패턴 조사하기 (Investigating patterns)", desc: "수학적 문제 탐구, 패턴 인식·서술, 일반 규칙 도출·검증·정당화" },
      { code: "C", title: "의사소통하기 (Communicating)", desc: "수학적 언어·다양한 표현(도표·표·기호)을 사용해 추론 과정을 논리적·완결적으로 전달" },
      { code: "D", title: "실생활에 수학 적용하기 (Applying mathematics in real-life contexts)", desc: "실제 상황을 수학적으로 모델링하고 결과의 타당성·정확성·실용적 의미를 성찰" },
    ],
    keyConcepts: ["형식", "논리", "관계"],
    relatedConcepts: ["변화", "동치", "일반화", "정당화", "측정", "모델", "패턴", "양", "표현", "공간", "체계", "검증"],
  },
  {
    group: "과학",
    aliases: ["과학", "Sciences"],
    aims: [
      "과학과 그 영향에 대한 이해·호기심 함양",
      "과학적 탐구 기능·기술 사용 능력 개발",
      "근거에 기반한 의사결정과 윤리적·국제적 인식",
      "협력·의사소통을 통한 과학적 사고",
    ],
    objectives: [
      { code: "A", title: "지식과 이해 (Knowing and understanding)", desc: "과학 지식을 활용해 문제를 해결하고 과학적 정보의 함의·판단을 분석·평가" },
      { code: "B", title: "탐구 및 설계하기 (Inquiring and designing)", desc: "검증 가능한 가설을 설명·도출하고 변인을 통제한 공정한 실험 설계" },
      { code: "C", title: "처리 및 평가하기 (Processing and evaluating)", desc: "자료를 수집·변환·해석하고 결과의 타당성·방법의 한계점을 평가하며 개선안 제시" },
      { code: "D", title: "과학의 영향 성찰하기 (Reflecting on the impacts of science)", desc: "과학적 활동의 세계적·윤리적·환경적 영향과 과학적 의사소통 방식을 분석·성찰" },
    ],
    keyConcepts: ["변화", "관계", "체계"],
    relatedConcepts: ["균형", "결과", "에너지", "환경", "증거", "형태", "기능", "상호작용", "모델", "운동", "패턴", "변환"],
  },
  {
    group: "체육과 보건",
    aliases: ["체육", "보건", "체육과 보건", "Physical and Health Education", "PHE"],
    aims: [
      "신체 활동을 통한 즐거움과 평생 건강한 생활 습관 형성",
      "신체적·사회적·인지적 능력의 균형 있는 발달",
      "공정한 경쟁·협력·리더십·책임감 함양",
      "건강·웰빙에 대한 비판적·성찰적 의사결정 능력 개발",
    ],
    objectives: [
      { code: "A", title: "지식과 이해 (Knowing and understanding)", desc: "체육·보건과 관련된 사실·용어·개념을 설명하고 신체 활동·건강 문제에 적용" },
      { code: "B", title: "수행 계획하기 (Planning for performance)", desc: "수행·건강 향상을 위한 목표 설정, 전략·계획 수립과 효과성 분석" },
      { code: "C", title: "적용 및 수행하기 (Applying and performing)", desc: "다양한 신체 활동에서 기능·전술·전략을 적용하고 의사소통하며 수행" },
      { code: "D", title: "수행 향상을 위한 성찰 (Reflecting and improving performance)", desc: "자신·타인의 수행을 분석·평가하고 목표 달성·웰빙을 위해 성찰·조정" },
    ],
    keyConcepts: ["변화", "의사소통", "발달", "관계"],
    relatedConcepts: ["적응", "균형", "선택", "에너지", "환경", "기능", "상호작용", "움직임", "관점", "정제(refinement)", "공간", "체계"],
  },
  {
    group: "디자인",
    aliases: ["디자인", "기술가정", "기가", "정보", "Design"],
    aims: [
      "디자인 사이클을 통해 호기심·창의성·문제 해결력 함양",
      "기술이 개인·사회·환경에 미치는 영향에 대한 비판적 이해",
      "다양한 맥락에서 적절한 도구·기법·전략을 책임감 있게 활용",
      "협력·소통을 통한 윤리적·지속가능한 해결책 모색",
    ],
    objectives: [
      { code: "A", title: "탐구 및 분석하기 (Inquiring and analysing)", desc: "문제·필요·기회를 설명하고 관련 사용자·기존 제품·연구를 분석해 디자인 사양 도출" },
      { code: "B", title: "아이디어 개발하기 (Developing ideas)", desc: "디자인 사양에 기반해 다양한 아이디어를 생성·평가·표현하고 최종 해결책의 계획 수립" },
      { code: "C", title: "해결책 제작하기 (Creating the solution)", desc: "계획에 따라 도구·기법을 적절히 사용해 기능적인 해결책을 제작하고 과정을 기록" },
      { code: "D", title: "평가하기 (Evaluating)", desc: "디자인 사양에 따라 해결책을 검증·평가하고 사용자·환경·사회에 미치는 영향과 개선점 성찰" },
    ],
    keyConcepts: ["의사소통", "발달", "체계"],
    relatedConcepts: ["적응", "협력", "평가", "형태", "기능", "혁신", "발명", "마크업(시장)", "관점", "자원", "지속가능성"],
  },
  {
    group: "예술",
    aliases: ["미술", "음악", "예술", "시각예술", "공연예술", "Arts", "Visual Arts", "Music", "Drama", "Dance"],
    aims: [
      "예술을 평생 즐기고 탐구하는 태도 함양",
      "다양한 문화·역사적 맥락에서 예술을 이해·감상·표현",
      "창의적·표현적 기능과 예술적 의도의 발달",
      "예술을 통한 자기·세계에 대한 비판적 성찰과 의사소통",
    ],
    objectives: [
      { code: "A", title: "조사하기 (Investigating)", desc: "예술 작품·맥락·예술가를 조사하고 새로운 통찰을 자신의 작업에 연결" },
      { code: "B", title: "개발하기 (Developing)", desc: "기능·기법을 연습·실험하고 예술적 의도를 계획·발전시킴" },
      { code: "C", title: "창작하기/공연하기 (Creating/Performing)", desc: "예술적 의도를 실현하는 작품을 창작·공연하고 창의적·기술적 능력을 보여줌" },
      { code: "D", title: "평가하기 (Evaluating)", desc: "자신의 예술적 과정·결과물·성장을 비판적으로 성찰하고 다음 단계 제시" },
    ],
    keyConcepts: ["미학", "변화", "의사소통", "정체성"],
    relatedConcepts: ["청중", "경계", "작곡/구성", "표현", "장르", "혁신", "해석", "내러티브", "연주/공연", "표현", "스타일", "시각 문화"],
  },
];

export function findGuide(subject?: string | null): SubjectGuide | undefined {
  if (!subject) return undefined;
  const s = subject.trim();
  return SUBJECT_GUIDES.find(
    (g) => g.group === s || g.aliases.some((a) => a === s || s.includes(a) || a.includes(s)),
  );
}

export function guidePromptSnippet(g: SubjectGuide): string {
  return [
    `[MYP 교과군: ${g.group}]`,
    `목적: ${g.aims.join(" / ")}`,
    `평가 기준:`,
    ...g.objectives.map((o) => `- 기준 ${o.code} ${o.title}: ${o.desc}`),
    `주요 개념: ${g.keyConcepts.join(", ")}`,
    `관련 개념: ${g.relatedConcepts.join(", ")}`,
    `※ 위 교과군 가이드의 어휘·관점·평가 기준 표현을 자연스럽게 활용해 생기부 문장을 작성/다듬으세요.`,
  ].join("\n");
}
```

---

## `supabase/migrations/20260601021413_78a870bd-111b-44c4-a1e7-3e4b8eb821e4.sql`

```sql

-- profiles
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name TEXT,
  school TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.profiles TO authenticated;
GRANT ALL ON public.profiles TO service_role;
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own profile select" ON public.profiles FOR SELECT TO authenticated USING (id = auth.uid());
CREATE POLICY "own profile insert" ON public.profiles FOR INSERT TO authenticated WITH CHECK (id = auth.uid());
CREATE POLICY "own profile update" ON public.profiles FOR UPDATE TO authenticated USING (id = auth.uid());

-- classes
CREATE TABLE public.classes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  grade TEXT,
  year INT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.classes TO authenticated;
GRANT ALL ON public.classes TO service_role;
ALTER TABLE public.classes ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own classes" ON public.classes FOR ALL TO authenticated USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());

-- students
CREATE TABLE public.students (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  class_id UUID REFERENCES public.classes(id) ON DELETE SET NULL,
  number INT,
  name TEXT NOT NULL,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.students TO authenticated;
GRANT ALL ON public.students TO service_role;
ALTER TABLE public.students ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own students" ON public.students FOR ALL TO authenticated USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());
CREATE INDEX ON public.students(class_id);

-- records (생기부 기록)
CREATE TABLE public.records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES public.students(id) ON DELETE CASCADE,
  category TEXT NOT NULL,           -- 교과세특 | 창체 | 행특 | 피드백 | 기타
  subject TEXT,                     -- 국어, 영어 등 (해당시)
  semester TEXT,                    -- 1학기/2학기 등
  content TEXT NOT NULL DEFAULT '',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.records TO authenticated;
GRANT ALL ON public.records TO service_role;
ALTER TABLE public.records ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own records" ON public.records FOR ALL TO authenticated USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());
CREATE INDEX ON public.records(student_id);

-- myp_assessments
CREATE TABLE public.myp_assessments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES public.students(id) ON DELETE CASCADE,
  subject TEXT NOT NULL,
  semester TEXT,
  criterion_a INT CHECK (criterion_a BETWEEN 0 AND 8),
  criterion_b INT CHECK (criterion_b BETWEEN 0 AND 8),
  criterion_c INT CHECK (criterion_c BETWEEN 0 AND 8),
  criterion_d INT CHECK (criterion_d BETWEEN 0 AND 8),
  comment TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.myp_assessments TO authenticated;
GRANT ALL ON public.myp_assessments TO service_role;
ALTER TABLE public.myp_assessments ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own myp" ON public.myp_assessments FOR ALL TO authenticated USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());
CREATE INDEX ON public.myp_assessments(student_id);

-- updated_at trigger function
CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END $$;

CREATE TRIGGER trg_profiles_updated BEFORE UPDATE ON public.profiles FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
CREATE TRIGGER trg_records_updated BEFORE UPDATE ON public.records FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
CREATE TRIGGER trg_myp_updated BEFORE UPDATE ON public.myp_assessments FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

-- auto profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
BEGIN
  INSERT INTO public.profiles (id, display_name)
  VALUES (NEW.id, COALESCE(NEW.raw_user_meta_data->>'display_name', split_part(NEW.email, '@', 1)))
  ON CONFLICT (id) DO NOTHING;
  RETURN NEW;
END $$;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

---

## `supabase/migrations/20260601021432_8d2f0bf4-0c5d-4e82-85b9-e11af5da38ed.sql`

```sql

CREATE OR REPLACE FUNCTION public.set_updated_at()
RETURNS TRIGGER LANGUAGE plpgsql SECURITY INVOKER SET search_path = public AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END $$;

REVOKE EXECUTE ON FUNCTION public.handle_new_user() FROM PUBLIC, anon, authenticated;
REVOKE EXECUTE ON FUNCTION public.set_updated_at() FROM PUBLIC, anon, authenticated;
```

---

## `supabase/migrations/20260603234915_d083cfa8-a15c-415e-ac45-df4845ca07a7.sql`

```sql

CREATE TABLE public.units (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id uuid NOT NULL,
  title text NOT NULL,
  subject text,
  grade text,
  semester text,
  hours integer,
  key_concept text,
  related_concepts text,
  global_context text,
  statement_of_inquiry text,
  inquiry_questions text,
  atl_skills text,
  learner_profile text,
  content_summary text,
  reflection text,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.units TO authenticated;
GRANT ALL ON public.units TO service_role;
ALTER TABLE public.units ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own units" ON public.units FOR ALL TO authenticated
  USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());
CREATE TRIGGER units_set_updated_at BEFORE UPDATE ON public.units
  FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();

CREATE TABLE public.assessment_plans (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  teacher_id uuid NOT NULL,
  unit_id uuid REFERENCES public.units(id) ON DELETE SET NULL,
  title text NOT NULL,
  subject text,
  semester text,
  task_description text,
  criteria jsonb NOT NULL DEFAULT '{}'::jsonb,
  rubric jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
GRANT SELECT, INSERT, UPDATE, DELETE ON public.assessment_plans TO authenticated;
GRANT ALL ON public.assessment_plans TO service_role;
ALTER TABLE public.assessment_plans ENABLE ROW LEVEL SECURITY;
CREATE POLICY "own plans" ON public.assessment_plans FOR ALL TO authenticated
  USING (teacher_id = auth.uid()) WITH CHECK (teacher_id = auth.uid());
CREATE TRIGGER plans_set_updated_at BEFORE UPDATE ON public.assessment_plans
  FOR EACH ROW EXECUTE FUNCTION public.set_updated_at();
```

---

## `supabase/migrations/20260604002649_2d6e51ea-5e5c-45a2-b3d4-bcd6600a77ae.sql`

```sql

ALTER TABLE public.units
  ADD COLUMN IF NOT EXISTS unit_no text,
  ADD COLUMN IF NOT EXISTS teachers text,
  ADD COLUMN IF NOT EXISTS sessions integer,
  ADD COLUMN IF NOT EXISTS evaluation_year text,
  ADD COLUMN IF NOT EXISTS criteria_used text,
  ADD COLUMN IF NOT EXISTS atl_numbers text,
  ADD COLUMN IF NOT EXISTS summative text;
```

# APTASK2
/*
Simple CRUD + Auth React App
Single-file React component (default export) using TailwindCSS for styling.

How to use:
1. Create a React app (Vite or Create React App).
   - For Vite (recommended):
     npm create vite@latest my-app -- --template react
     cd my-app
     npm install
2. Install TailwindCSS (optional but recommended for the provided styling).
   Follow Tailwind docs for React + Vite / CRA: https://tailwindcss.com/docs/guides/vite
3. Replace src/App.jsx with the contents of this file. Start the dev server (npm run dev / npm start).

Notes:
- This is a client-only app that stores users and items in localStorage so you can run without a server.
- Authentication is basic: passwords are hashed using the browser Web Crypto API (SHA-256) before storing.
- Token is a simple base64 string saved in localStorage; it is not secure for production.
- If you want a real backend (Express + SQLite/Postgres) with JWT, I can add that next.

*/

import React, { useEffect, useState } from "react";

// ---------- Utilities ----------
async function hashPassword(password) {
  const enc = new TextEncoder();
  const data = enc.encode(password);
  const hashBuffer = await crypto.subtle.digest("SHA-256", data);
  const hashArray = Array.from(new Uint8Array(hashBuffer));
  return hashArray.map((b) => b.toString(16).padStart(2, "0")).join("");
}

function uid(prefix = "id") {
  return prefix + "_" + Math.random().toString(36).slice(2, 9);
}

// LocalStorage-backed "database"
const DB = {
  usersKey: "crud_users_v1",
  itemsKey: "crud_items_v1",

  readUsers() {
    try {
      return JSON.parse(localStorage.getItem(this.usersKey) || "[]");
    } catch (e) {
      return [];
    }
  },
  writeUsers(users) {
    localStorage.setItem(this.usersKey, JSON.stringify(users));
  },
  readItems() {
    try {
      return JSON.parse(localStorage.getItem(this.itemsKey) || "[]");
    } catch (e) {
      return [];
    }
  },
  writeItems(items) {
    localStorage.setItem(this.itemsKey, JSON.stringify(items));
  },
};

// Auth helpers
async function registerUser({ username, password }) {
  const users = DB.readUsers();
  if (users.find((u) => u.username === username)) {
    throw new Error("Username already taken");
  }
  const pwHash = await hashPassword(password);
  const user = { id: uid("user"), username, passwordHash: pwHash, createdAt: Date.now() };
  users.push(user);
  DB.writeUsers(users);
  return { id: user.id, username: user.username };
}

async function authenticate({ username, password }) {
  const users = DB.readUsers();
  const pwHash = await hashPassword(password);
  const user = users.find((u) => u.username === username && u.passwordHash === pwHash);
  if (!user) throw new Error("Invalid credentials");
  // simple token (not secure) - base64 of id:username:timestamp
  const token = btoa(`${user.id}:${user.username}:${Date.now()}`);
  localStorage.setItem("crud_token", token);
  localStorage.setItem("crud_current_user", JSON.stringify({ id: user.id, username: user.username }));
  return { token, user: { id: user.id, username: user.username } };
}

function signOut() {
  localStorage.removeItem("crud_token");
  localStorage.removeItem("crud_current_user");
}

function getCurrentUser() {
  try {
    return JSON.parse(localStorage.getItem("crud_current_user"));
  } catch (e) {
    return null;
  }
}

// ---------- CRUD for "notes" ----------
function createItem({ title, content, ownerId }) {
  const items = DB.readItems();
  const item = {
    id: uid("item"),
    title,
    content,
    ownerId,
    createdAt: Date.now(),
    updatedAt: Date.now(),
  };
  items.push(item);
  DB.writeItems(items);
  return item;
}

function updateItem(id, { title, content }) {
  const items = DB.readItems();
  const idx = items.findIndex((i) => i.id === id);
  if (idx === -1) throw new Error("Item not found");
  items[idx] = { ...items[idx], title, content, updatedAt: Date.now() };
  DB.writeItems(items);
  return items[idx];
}

function deleteItem(id) {
  let items = DB.readItems();
  items = items.filter((i) => i.id !== id);
  DB.writeItems(items);
}

function readItemsForUser(ownerId) {
  return DB.readItems().filter((i) => i.ownerId === ownerId).sort((a, b) => b.updatedAt - a.updatedAt);
}

// ---------- UI Components ----------
function AuthBox({ onSignIn }) {
  const [mode, setMode] = useState("login"); // or register
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  async function handleSubmit(e) {
    e.preventDefault();
    setError(null);
    setLoading(true);
    try {
      if (mode === "register") {
        await registerUser({ username: username.trim(), password });
        // auto-login after registration
        const res = await authenticate({ username: username.trim(), password });
        onSignIn(res.user);
      } else {
        const res = await authenticate({ username: username.trim(), password });
        onSignIn(res.user);
      }
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="max-w-md w-full bg-white rounded-2xl shadow p-6">
      <h2 className="text-2xl font-semibold mb-4">{mode === "register" ? "Create account" : "Sign in"}</h2>
      <form onSubmit={handleSubmit} className="space-y-4">
        <div>
          <label className="block text-sm font-medium">Username</label>
          <input
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            required
            minLength={3}
            className="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2"
            placeholder="yourname"
          />
        </div>
        <div>
          <label className="block text-sm font-medium">Password</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
            minLength={6}
            className="mt-1 block w-full rounded-md border-gray-300 shadow-sm p-2"
            placeholder="at least 6 chars"
          />
        </div>
        {error && <div className="text-red-600 text-sm">{error}</div>}
        <div className="flex items-center justify-between">
          <button
            type="submit"
            disabled={loading}
            className="px-4 py-2 rounded bg-indigo-600 text-white font-medium hover:bg-indigo-700 disabled:opacity-60"
          >
            {loading ? "Working..." : mode === "register" ? "Register" : "Sign in"}
          </button>
          <button
            type="button"
            onClick={() => setMode(mode === "register" ? "login" : "register")}
            className="text-sm text-gray-600 underline"
          >
            {mode === "register" ? "Already have an account? Sign in" : "New? Create an account"}
          </button>
        </div>
      </form>
    </div>
  );
}

function ItemEditor({ initial = null, onSave, onCancel }) {
  const [title, setTitle] = useState(initial ? initial.title : "");
  const [content, setContent] = useState(initial ? initial.content : "");

  function submit(e) {
    e.preventDefault();
    if (title.trim().length === 0) return;
    onSave({ title: title.trim(), content: content.trim() });
  }

  return (
    <form onSubmit={submit} className="space-y-2">
      <input
        value={title}
        onChange={(e) => setTitle(e.target.value)}
        placeholder="Title"
        className="w-full rounded border p-2"
        required
      />
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        placeholder="Content (optional)"
        className="w-full rounded border p-2 h-24"
      />
      <div className="flex gap-2">
        <button type="submit" className="px-3 py-1 rounded bg-green-600 text-white">Save</button>
        <button type="button" onClick={onCancel} className="px-3 py-1 rounded border">Cancel</button>
      </div>
    </form>
  );
}

function ItemsList({ items, onEdit, onDelete }) {
  if (!items.length) return <div className="text-gray-500">No items yet. Create one!</div>;
  return (
    <div className="space-y-3">
      {items.map((it) => (
        <div key={it.id} className="p-3 border rounded-lg bg-white shadow-sm">
          <div className="flex items-start justify-between">
            <div>
              <h3 className="text-lg font-medium">{it.title}</h3>
              <p className="text-sm text-gray-600 mt-1 whitespace-pre-wrap">{it.content}</p>
              <div className="text-xs text-gray-400 mt-2">Updated: {new Date(it.updatedAt).toLocaleString()}</div>
            </div>
            <div className="flex flex-col gap-2 ml-4">
              <button onClick={() => onEdit(it)} className="text-sm px-2 py-1 rounded border">Edit</button>
              <button onClick={() => onDelete(it.id)} className="text-sm px-2 py-1 rounded bg-red-600 text-white">Delete</button>
            </div>
          </div>
        </div>
      ))}
    </div>
  );
}

// ---------- Main App ----------
export default function App() {
  const [user, setUser] = useState(getCurrentUser());
  const [items, setItems] = useState([]);
  const [editing, setEditing] = useState(null);
  const [creating, setCreating] = useState(false);
  const [message, setMessage] = useState(null);

  function loadItemsForCurrent() {
    if (!user) return setItems([]);
    setItems(readItemsForUser(user.id));
  }

  useEffect(() => {
    loadItemsForCurrent();
    // listen to localStorage changes from other tabs
    function onStorage() {
      loadItemsForCurrent();
    }
    window.addEventListener("storage", onStorage);
    return () => window.removeEventListener("storage", onStorage);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [user]);

  function handleSignIn(u) {
    setUser(u);
    setMessage({ type: "success", text: `Welcome, ${u.username}!` });
    setTimeout(() => setMessage(null), 2500);
  }

  function handleSignOut() {
    signOut();
    setUser(null);
    setItems([]);
  }

  function handleCreate(data) {
    try {
      const it = createItem({ ...data, ownerId: user.id });
      setCreating(false);
      loadItemsForCurrent();
      setMessage({ type: "success", text: "Created" });
    } catch (e) {
      setMessage({ type: "error", text: e.message });
    }
    setTimeout(() => setMessage(null), 1500);
  }

  function handleSaveEdit(data) {
    try {
      updateItem(editing.id, data);
      setEditing(null);
      loadItemsForCurrent();
      setMessage({ type: "success", text: "Saved" });
    } catch (e) {
      setMessage({ type: "error", text: e.message });
    }
    setTimeout(() => setMessage(null), 1500);
  }

  function handleDelete(id) {
    if (!confirm("Delete this item?")) return;
    deleteItem(id);
    loadItemsForCurrent();
    setMessage({ type: "success", text: "Deleted" });
    setTimeout(() => setMessage(null), 1500);
  }

  return (
    <div className="min-h-screen bg-gray-50 p-6 font-sans">
      <div className="max-w-4xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <h1 className="text-2xl font-bold">Simple CRUD + Auth</h1>
          <div className="flex items-center gap-4">
            {user ? (
              <>
                <div className="text-sm text-gray-700">Signed in as <strong>{user.username}</strong></div>
                <button onClick={handleSignOut} className="px-3 py-1 rounded border">Sign out</button>
              </>
            ) : (
              <div className="text-sm text-gray-600">Not signed in</div>
            )}
          </div>
        </header>

        {message && (
          <div className={`p-3 rounded mb-4 ${message.type === "error" ? "bg-red-100 text-red-700" : "bg-green-100 text-green-700"}`}>
            {message.text}
          </div>
        )}

        <main>
          {!user ? (
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <div className="mb-3 text-gray-700">This demo stores everything in your browser's localStorage. You can register a user, login, and create/edit/delete notes (CRUD).</div>
                <AuthBox onSignIn={handleSignIn} />
              </div>
              <div className="hidden md:block">
                <div className="bg-white p-6 rounded-2xl shadow">
                  <h3 className="text-lg font-medium mb-2">Why local demo?</h3>
                  <ul className="list-disc pl-5 text-sm text-gray-600">
                    <li>Runs instantly without a backend</li>
                    <li>Good for prototyping UI + flows</li>
                    <li>Not secure for production — passwords are hashed but stored locally</li>
                  </ul>
                </div>
              </div>
            </div>
          ) : (
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
              <div className="md:col-span-2">
                <div className="mb-4 flex items-center justify-between">
                  <h2 className="text-xl font-semibold">Your Notes</h2>
                  <div>
                    <button onClick={() => { setCreating(true); setEditing(null); }} className="px-3 py-1 rounded bg-indigo-600 text-white">New</button>
                  </div>
                </div>

                <div>
                  {creating && (
                    <div className="mb-4 p-4 bg-white rounded shadow">
                      <h3 className="font-medium mb-2">Create note</h3>
                      <ItemEditor onSave={handleCreate} onCancel={() => setCreating(false)} />
                    </div>
                  )}

                  {editing && (
                    <div className="mb-4 p-4 bg-white rounded shadow">
                      <h3 className="font-medium mb-2">Edit note</h3>
                      <ItemEditor initial={editing} onSave={handleSaveEdit} onCancel={() => setEditing(null)} />
                    </div>
                  )}

                  <ItemsList items={items} onEdit={(it) => { setEditing(it); setCreating(false); }} onDelete={handleDelete} />
                </div>
              </div>

              <aside className="bg-white p-4 rounded shadow">
                <h3 className="font-medium mb-2">Account</h3>
                <div className="text-sm text-gray-700 mb-3">Username: <strong>{user.username}</strong></div>
                <div className="text-xs text-gray-500">Tip: open a different browser or incognito window to test registration/login flows.</div>
                <hr className="my-3" />
                <div className="text-sm text-gray-600">Storage keys used:</div>
                <ul className="text-xs text-gray-500 list-disc pl-5">
                  <li>{DB.usersKey}</li>
                  <li>{DB.itemsKey}</li>
                  <li>crud_token</li>
                  <li>crud_current_user</li>
                </ul>
              </aside>
            </div>
          )}
        </main>

        <footer className="mt-8 text-center text-xs text-gray-500">Demo — not for production. Ask me to add a Node/Express backend and secure JWT authentication.</footer>
      </div>
    </div>
  );
}

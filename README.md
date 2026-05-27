import { useState, useMemo, useCallback } from "react";

// ─── Constants ───────────────────────────────────────────────────────────────

const UNIT_TO_BASE = { g:1,kg:1000,oz:28.3495,lb:453.592,ml:1,l:1000,fl_oz:29.5735,cup:236.588,tbsp:14.7868,tsp:4.92892,unit:null };
const UNIT_LABELS = { g:"g",kg:"kg",oz:"oz",lb:"lb",ml:"ml",l:"L",fl_oz:"fl oz",cup:"cup",tbsp:"tbsp",tsp:"tsp",unit:"unit" };
const UNIT_GROUPS = { Weight:["g","kg","oz","lb"], Volume:["ml","l","fl_oz","cup","tbsp","tsp"], Count:["unit"] };

const CATEGORIES = ["Produce","Protein","Dairy","Pantry","Seafood","Bakery","Beverage","Spices","Other"];

const CURRENCIES = [
  { code:"HNL", symbol:"L",  name:"Honduran Lempira",   rate:1      },
  { code:"USD", symbol:"$",  name:"US Dollar",           rate:0.0403 },
  { code:"EUR", symbol:"€",  name:"Euro",                rate:0.0371 },
  { code:"MXN", symbol:"$",  name:"Mexican Peso",        rate:0.686  },
  { code:"GTQ", symbol:"Q",  name:"Guatemalan Quetzal",  rate:0.312  },
  { code:"GBP", symbol:"£",  name:"British Pound",       rate:0.0318 },
];

function convertToBase(amount, unit) {
  const f = UNIT_TO_BASE[unit];
  return f === null ? null : amount * f;
}

function fmt(n, decimals=2) { return Number(n).toFixed(decimals); }

function uid() { return Date.now() + Math.random().toString(36).slice(2); }

// ─── Seed data ───────────────────────────────────────────────────────────────
const SEED_MARKET = [
  { id:"m1", name:"Lettuce",        category:"Produce",  purchaseQty:1,   purchaseUnit:"lb",  price:100,  waste:10 },
  { id:"m2", name:"Chicken Breast", category:"Protein",  purchaseQty:1,   purchaseUnit:"kg",  price:120,  waste:5  },
  { id:"m3", name:"Olive Oil",      category:"Pantry",   purchaseQty:1,   purchaseUnit:"l",   price:200,  waste:0  },
  { id:"m4", name:"Parmesan",       category:"Dairy",    purchaseQty:200, purchaseUnit:"g",   price:85,   waste:0  },
  { id:"m5", name:"Croutons",       category:"Bakery",   purchaseQty:250, purchaseUnit:"g",   price:45,   waste:0  },
  { id:"m6", name:"Garlic",         category:"Produce",  purchaseQty:1,   purchaseUnit:"unit",price:5,    waste:10 },
  { id:"m7", name:"Lemon",          category:"Produce",  purchaseQty:1,   purchaseUnit:"unit",price:8,    waste:20 },
  { id:"m8", name:"Egg Yolk",       category:"Dairy",    purchaseQty:1,   purchaseUnit:"unit",price:6,    waste:0  },
  { id:"m9", name:"Dijon Mustard",  category:"Pantry",   purchaseQty:200, purchaseUnit:"g",   price:55,   waste:0  },
  { id:"m10",name:"Black Pepper",   category:"Spices",   purchaseQty:50,  purchaseUnit:"g",   price:30,   waste:0  },
];

const SEED_RECIPES = [
  {
    id:"r1", name:"Caesar Dressing",
    ingredients:[
      { id:"i1", name:"Garlic",        qty:2,   unit:"unit", type:"market" },
      { id:"i2", name:"Lemon",         qty:0.5, unit:"unit", type:"market" },
      { id:"i3", name:"Egg Yolk",      qty:2,   unit:"unit", type:"market" },
      { id:"i4", name:"Olive Oil",     qty:4,   unit:"tbsp", type:"market" },
      { id:"i5", name:"Dijon Mustard", qty:10,  unit:"g",    type:"market" },
      { id:"i6", name:"Parmesan",      qty:30,  unit:"g",    type:"market" },
      { id:"i7", name:"Black Pepper",  qty:2,   unit:"g",    type:"market" },
    ]
  },
  {
    id:"r2", name:"Caesar Salad",
    ingredients:[
      { id:"i8",  name:"Lettuce",         qty:150, unit:"g",    type:"market" },
      { id:"i9",  name:"Chicken Breast",  qty:150, unit:"g",    type:"market" },
      { id:"i10", name:"Croutons",        qty:30,  unit:"g",    type:"market" },
      { id:"i11", name:"Parmesan",        qty:20,  unit:"g",    type:"market" },
      { id:"i12", name:"Caesar Dressing", qty:60,  unit:"g",    type:"recipe", recipeId:"r1" },
    ]
  },
];

// ─── Cost engine ─────────────────────────────────────────────────────────────
function useCostEngine(market, recipes) {
  const marketMap = useMemo(() => {
    const m = {};
    market.forEach(item => { m[item.name.toLowerCase()] = item; });
    return m;
  }, [market]);

  const costPerBase = useCallback((mi) => {
    const base = convertToBase(mi.purchaseQty, mi.purchaseUnit);
    if (base === null) {
      const usable = mi.purchaseQty * (1 - mi.waste / 100);
      return mi.price / usable;
    }
    const usable = base * (1 - mi.waste / 100);
    return mi.price / usable;
  }, []);

  const calcIngredientCost = useCallback((ing, multiplier = 1) => {
    if (ing.type === "recipe") {
      const sub = recipes.find(r => r.id === ing.recipeId);
      if (!sub) return { cost: null, matched: false };
      const subCost = calcRecipeTotalBase(sub, 1);
      // ing.qty is grams of the sub-recipe, cost distributed by weight
      // Simple: treat the sub-recipe total as the cost for the stated portion
      // We need to know total weight of sub-recipe to prorate
      const subWeight = sub.ingredients.reduce((acc, si) => {
        const base = convertToBase(si.qty, si.unit);
        return acc + (base || 0);
      }, 0);
      if (subWeight === 0) return { cost: subCost * multiplier, matched: true };
      const portionBase = convertToBase(ing.qty, ing.unit) || ing.qty;
      return { cost: (portionBase / subWeight) * subCost * multiplier, matched: true };
    }
    const mi = marketMap[ing.name.toLowerCase()];
    if (!mi) return { cost: null, matched: false };
    const base = convertToBase(ing.qty, ing.unit);
    const cpb = costPerBase(mi);
    const cost = base === null ? ing.qty * cpb : base * cpb;
    return { cost: cost * multiplier, matched: true, waste: mi.waste };
  }, [marketMap, recipes, costPerBase]);

  function calcRecipeTotalBase(recipe, multiplier = 1) {
    return recipe.ingredients.reduce((sum, ing) => {
      const { cost } = calcIngredientCost(ing, multiplier);
      return sum + (cost || 0);
    }, 0);
  }

  return { marketMap, costPerBase, calcIngredientCost, calcRecipeTotalBase };
}

// ─── PDF Export ──────────────────────────────────────────────────────────────
async function exportPDF(recipe, costs, totalCost, multiplier, currency, currencyRate, foodCostPct) {
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ orientation:"portrait", unit:"mm", format:"a4" });
  const W = 210, pad = 18;
  let y = 22;

  // Header bar
  doc.setFillColor(26,23,20);
  doc.rect(0,0,W,30,"F");
  doc.setTextColor(247,227,160);
  doc.setFontSize(18);
  doc.setFont("helvetica","bold");
  doc.text("Kitchen Cost Pro", pad, 13);
  doc.setFontSize(10);
  doc.setFont("helvetica","normal");
  doc.setTextColor(200,180,140);
  doc.text(`Recipe Cost Report`, pad, 21);
  doc.text(new Date().toLocaleDateString(), W - pad, 21, { align:"right" });
  y = 40;

  // Recipe name
  doc.setTextColor(26,23,20);
  doc.setFontSize(16);
  doc.setFont("helvetica","bold");
  doc.text(recipe.name, pad, y);
  y += 6;
  doc.setFontSize(9);
  doc.setFont("helvetica","normal");
  doc.setTextColor(100,95,90);
  doc.text(`Multiplier: ×${multiplier}  |  Currency: ${currency.code}`, pad, y);
  y += 10;

  // Table header
  const cols = [pad, 90, 130, 165];
  doc.setFillColor(240,236,228);
  doc.rect(pad, y-4, W - pad*2, 7, "F");
  doc.setFontSize(8);
  doc.setFont("helvetica","bold");
  doc.setTextColor(80,70,65);
  ["Ingredient","Qty","Type","Cost"].forEach((h,i) => doc.text(h, cols[i], y));
  y += 5;

  doc.setFont("helvetica","normal");
  doc.setFontSize(9);
  costs.forEach((ing, idx) => {
    if (y > 265) { doc.addPage(); y = 20; }
    if (idx % 2 === 0) { doc.setFillColor(250,248,244); doc.rect(pad, y-3.5, W-pad*2, 7, "F"); }
    doc.setTextColor(26,23,20);
    doc.text(ing.name, cols[0], y);
    doc.text(`${ing.qty} ${UNIT_LABELS[ing.unit]}`, cols[1], y);
    if (ing.matched) { doc.setTextColor(45,122,79); } else { doc.setTextColor(181,48,48); }
    doc.text(ing.type==="recipe" ? "Sub-recipe" : "Market", cols[2], y);
    doc.setTextColor(26,23,20);
    doc.text(ing.cost != null ? `${currency.symbol} ${fmt(ing.cost * currencyRate)}` : "—", cols[3], y);
    y += 7;
  });

  y += 4;
  doc.setDrawColor(200,190,180);
  doc.line(pad, y, W-pad, y);
  y += 7;

  // Totals box
  doc.setFillColor(26,23,20);
  doc.roundedRect(pad, y, W-pad*2, 36, 3, 3, "F");
  doc.setTextColor(180,160,120);
  doc.setFontSize(8);
  doc.setFont("helvetica","normal");
  const converted = totalCost * currencyRate;
  const rows = [
    ["Total Dish Cost", `${currency.symbol} ${fmt(converted)}`],
    ["Suggested Selling Price", `${currency.symbol} ${fmt(converted / (foodCostPct / 100))}`],
    ["Food Cost Target", `${foodCostPct}%`],
    [`Gross Margin`, `${fmt(100 - foodCostPct)}%`],
  ];
  rows.forEach((row, i) => {
    doc.text(row[0], pad+6, y+9+i*7);
    if (i===0||i===1) { doc.setTextColor(247,227,160); } else { doc.setTextColor(200,180,120); }
    doc.setFont("helvetica", i<2?"bold":"normal");
    doc.setFontSize(i<2?10:8);
    doc.text(row[1], W-pad-6, y+9+i*7, { align:"right" });
    doc.setFont("helvetica","normal");
    doc.setFontSize(8);
    doc.setTextColor(180,160,120);
  });

  // Footer
  doc.setFontSize(7);
  doc.setTextColor(160,150,140);
  doc.text("Generated by Kitchen Cost Pro", W/2, 288, { align:"center" });

  doc.save(`${recipe.name.replace(/\s+/g,"-")}-cost.pdf`);
}

// ─── Small shared UI ─────────────────────────────────────────────────────────
function UnitSelect({ value, onChange, style }) {
  return (
    <select value={value} onChange={e=>onChange(e.target.value)} className="sf" style={style}>
      {Object.entries(UNIT_GROUPS).map(([g,units])=>(
        <optgroup key={g} label={g}>
          {units.map(u=><option key={u} value={u}>{UNIT_LABELS[u]}</option>)}
        </optgroup>
      ))}
    </select>
  );
}

function Badge({ children, variant="green" }) {
  return <span className={`badge badge-${variant}`}>{children}</span>;
}

function Modal({ title, onClose, children }) {
  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-box" onClick={e=>e.stopPropagation()}>
        <div className="modal-header">
          <span>{title}</span>
          <button className="modal-close" onClick={onClose}>✕</button>
        </div>
        <div className="modal-body">{children}</div>
      </div>
    </div>
  );
}

// ─── Main App ─────────────────────────────────────────────────────────────────
export default function App() {
  const [tab, setTab] = useState("recipes");
  const [market, setMarket] = useState(SEED_MARKET);
  const [recipes, setRecipes] = useState(SEED_RECIPES);
  const [selectedRecipeId, setSelectedRecipeId] = useState("r2");
  const [multiplier, setMultiplier] = useState(1);
  const [foodCostPct, setFoodCostPct] = useState(30);
  const [currency, setCurrency] = useState(CURRENCIES[0]);
  const [filterCat, setFilterCat] = useState("All");
  const [jspdfReady, setJspdfReady] = useState(false);

  // Load jsPDF lazily
  useMemo(() => {
    if (!window.jspdf) {
      const s = document.createElement("script");
      s.src = "https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js";
      s.onload = () => setJspdfReady(true);
      document.head.appendChild(s);
    } else setJspdfReady(true);
  }, []);

  const { calcIngredientCost, calcRecipeTotalBase } = useCostEngine(market, recipes);

  const currentRecipe = recipes.find(r => r.id === selectedRecipeId);

  const recipeCosts = useMemo(() => {
    if (!currentRecipe) return [];
    return currentRecipe.ingredients.map(ing => {
      const { cost, matched, waste } = calcIngredientCost(ing, multiplier);
      return { ...ing, cost, matched, waste };
    });
  }, [currentRecipe, market, recipes, multiplier]);

  const totalHNL = recipeCosts.reduce((s,i) => s+(i.cost||0), 0);
  const totalConverted = totalHNL * currency.rate;
  const suggestedPrice = totalConverted / (foodCostPct / 100);

  return (
    <>
      <style>{CSS}</style>
      <div className="app">
        {/* ── Top bar ── */}
        <header className="topbar">
          <div className="topbar-brand">
            <span className="brand-icon">🍳</span>
            <span className="brand-name">Kitchen Cost <em>Pro</em></span>
          </div>
          <div className="topbar-controls">
            <div className="ctrl-group">
              <label className="ctrl-label">Currency</label>
              <select className="ctrl-select" value={currency.code} onChange={e=>setCurrency(CURRENCIES.find(c=>c.code===e.target.value))}>
                {CURRENCIES.map(c=><option key={c.code} value={c.code}>{c.code} — {c.name}</option>)}
              </select>
            </div>
          </div>
        </header>

        {/* ── Tabs ── */}
        <nav className="tabs">
          {[["recipes","🍽 Recipes"],["market","🛒 Supermarket"]].map(([k,l])=>(
            <button key={k} className={`tab-btn ${tab===k?"active":""}`} onClick={()=>setTab(k)}>{l}</button>
          ))}
        </nav>

        {tab === "market" && (
          <MarketTab
            market={market} setMarket={setMarket}
            filterCat={filterCat} setFilterCat={setFilterCat}
            currency={currency}
          />
        )}

        {tab === "recipes" && (
          <RecipesTab
            recipes={recipes} setRecipes={setRecipes}
            selectedRecipeId={selectedRecipeId} setSelectedRecipeId={setSelectedRecipeId}
            currentRecipe={currentRecipe}
            multiplier={multiplier} setMultiplier={setMultiplier}
            foodCostPct={foodCostPct} setFoodCostPct={setFoodCostPct}
            currency={currency}
            recipeCosts={recipeCosts}
            totalConverted={totalConverted}
            suggestedPrice={suggestedPrice}
            calcRecipeTotalBase={calcRecipeTotalBase}
            jspdfReady={jspdfReady}
            onExportPDF={() => exportPDF(currentRecipe, recipeCosts, totalHNL, multiplier, currency, currency.rate, foodCostPct)}
          />
        )}
      </div>
    </>
  );
}

// ─── Market Tab ───────────────────────────────────────────────────────────────
function MarketTab({ market, setMarket, filterCat, setFilterCat, currency }) {
  const empty = { name:"", category:"Produce", purchaseQty:"", purchaseUnit:"lb", price:"", waste:"0" };
  const [form, setForm] = useState(empty);
  const [editId, setEditId] = useState(null);

  function f(k){ return v => setForm(p=>({...p,[k]:v})); }

  function addItem() {
    if(!form.name||!form.purchaseQty||!form.price) return;
    setMarket(p=>[...p,{...form,id:uid(),purchaseQty:+form.purchaseQty,price:+form.price,waste:+form.waste}]);
    setForm(empty);
  }

  function updateField(id,k,v) {
    setMarket(p=>p.map(i=>i.id===id?{...i,[k]:isNaN(v)||k==="name"||k==="category"||k==="purchaseUnit"?v:+v}:i));
  }

  function costPerBase(mi) {
    const base = convertToBase(mi.purchaseQty, mi.purchaseUnit);
    if(base===null){ return mi.price/(mi.purchaseQty*(1-mi.waste/100)); }
    return mi.price/(base*(1-mi.waste/100));
  }

  const cats = ["All",...CATEGORIES];
  const filtered = filterCat==="All" ? market : market.filter(i=>i.category===filterCat);

  // Group
  const grouped = {};
  filtered.forEach(i => {
    const g = i.category||"Other";
    if(!grouped[g]) grouped[g]=[];
    grouped[g].push(i);
  });

  return (
    <div>
      {/* Add form */}
      <div className="card">
        <div className="card-head"><h2>Add Ingredient</h2></div>
        <div className="card-body">
          <div className="grid-6">
            <div className="field full-2">
              <label className="fl">Name</label>
              <input className="if" value={form.name} onChange={e=>f("name")(e.target.value)} placeholder="e.g. Lettuce"/>
            </div>
            <div className="field">
              <label className="fl">Category</label>
              <select className="sf" value={form.category} onChange={e=>f("category")(e.target.value)}>
                {CATEGORIES.map(c=><option key={c}>{c}</option>)}
              </select>
            </div>
            <div className="field">
              <label className="fl">Qty</label>
              <input className="if" type="number" value={form.purchaseQty} onChange={e=>f("purchaseQty")(e.target.value)} placeholder="1"/>
            </div>
            <div className="field">
              <label className="fl">Unit</label>
              <UnitSelect value={form.purchaseUnit} onChange={f("purchaseUnit")}/>
            </div>
            <div className="field">
              <label className="fl">Price ({currency.symbol})</label>
              <input className="if" type="number" value={form.price} onChange={e=>f("price")(e.target.value)} placeholder="0"/>
            </div>
            <div className="field">
              <label className="fl">Waste %</label>
              <input className="if" type="number" value={form.waste} onChange={e=>f("waste")(e.target.value)} placeholder="0"/>
            </div>
            <div className="field" style={{display:"flex",alignItems:"flex-end"}}>
              <button className="btn btn-accent" onClick={addItem}>+ Add</button>
            </div>
          </div>
        </div>
      </div>

      {/* Category filter */}
      <div className="cat-filter">
        {cats.map(c=>(
          <button key={c} className={`cat-pill ${filterCat===c?"active":""}`} onClick={()=>setFilterCat(c)}>{c}</button>
        ))}
      </div>

      {/* Grouped tables */}
      {Object.entries(grouped).map(([cat, items])=>(
        <div className="card" key={cat} style={{marginBottom:16}}>
          <div className="card-head">
            <h2>{cat} <span className="count-badge">{items.length}</span></h2>
          </div>
          <table className="tbl">
            <thead><tr>
              <th>Ingredient</th><th>Purchase</th><th>Price ({currency.symbol})</th><th>Waste</th><th>Usable cost/base</th><th></th>
            </tr></thead>
            <tbody>
              {items.map(item=>{
                const cpb = costPerBase(item);
                const isCount = UNIT_TO_BASE[item.purchaseUnit]===null;
                return (
                  <tr key={item.id}>
                    <td><strong>{item.name}</strong></td>
                    <td className="muted">{item.purchaseQty} {UNIT_LABELS[item.purchaseUnit]}</td>
                    <td>
                      <input className="inline-input" type="number" value={item.price}
                        onChange={e=>updateField(item.id,"price",e.target.value)}/>
                    </td>
                    <td>
                      <div style={{display:"flex",alignItems:"center",gap:4}}>
                        <input className="inline-input" type="number" value={item.waste} style={{width:52}}
                          onChange={e=>updateField(item.id,"waste",e.target.value)}/>
                        <span className="muted">%</span>
                        {item.waste>0&&<span style={{color:"var(--red)",fontSize:"0.8rem"}}>🗑</span>}
                      </div>
                    </td>
                    <td>
                      <Badge variant="green">
                        {currency.symbol} {fmt(cpb*currency.rate,4)} /{isCount?"unit":"g·ml"}
                      </Badge>
                    </td>
                    <td>
                      <button className="icon-btn danger" onClick={()=>setMarket(p=>p.filter(i=>i.id!==item.id))}>✕</button>
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        </div>
      ))}
    </div>
  );
}

// ─── Recipes Tab ──────────────────────────────────────────────────────────────
function RecipesTab({
  recipes, setRecipes, selectedRecipeId, setSelectedRecipeId,
  currentRecipe, multiplier, setMultiplier, foodCostPct, setFoodCostPct,
  currency, recipeCosts, totalConverted, suggestedPrice,
  calcRecipeTotalBase, jspdfReady, onExportPDF
}) {
  const [newName, setNewName] = useState("");
  const [ingForm, setIngForm] = useState({ name:"", qty:"", unit:"g", type:"market", recipeId:"" });
  const [showSubPicker, setShowSubPicker] = useState(false);

  function addRecipe() {
    if(!newName.trim()) return;
    const r = { id:uid(), name:newName.trim(), ingredients:[] };
    setRecipes(p=>[...p,r]);
    setSelectedRecipeId(r.id);
    setNewName("");
  }

  function deleteRecipe(id) {
    setRecipes(p=>p.filter(r=>r.id!==id));
    if(selectedRecipeId===id) setSelectedRecipeId(recipes[0]?.id||null);
  }

  function addIngredient() {
    if(!ingForm.qty) return;
    if(ingForm.type==="market"&&!ingForm.name) return;
    if(ingForm.type==="recipe"&&!ingForm.recipeId) return;
    const newIng = { id:uid(), ...ingForm, qty:+ingForm.qty };
    if(ingForm.type==="recipe"){
      const sub = recipes.find(r=>r.id===ingForm.recipeId);
      newIng.name = sub?.name || "Sub-recipe";
    }
    setRecipes(p=>p.map(r=>r.id===selectedRecipeId?{...r,ingredients:[...r.ingredients,newIng]}:r));
    setIngForm({ name:"", qty:"", unit:"g", type:"market", recipeId:"" });
  }

  function removeIngredient(ingId) {
    setRecipes(p=>p.map(r=>r.id===selectedRecipeId?{...r,ingredients:r.ingredients.filter(i=>i.id!==ingId)}:r));
  }

  const otherRecipes = recipes.filter(r=>r.id!==selectedRecipeId);
  const margin = 100 - foodCostPct;

  return (
    <div>
      {/* Recipe selector */}
      <div className="card">
        <div className="card-head"><h2>Recipes</h2></div>
        <div className="card-body">
          <div className="recipe-pills">
            {recipes.map(r=>(
              <div key={r.id} className={`recipe-pill-wrap ${r.id===selectedRecipeId?"active":""}`}>
                <button className="recipe-pill-btn" onClick={()=>setSelectedRecipeId(r.id)}>{r.name}</button>
                {recipes.length>1&&<button className="recipe-pill-del" onClick={()=>deleteRecipe(r.id)}>✕</button>}
              </div>
            ))}
          </div>
          <div className="inline-add">
            <input className="if" value={newName} onChange={e=>setNewName(e.target.value)} placeholder="New recipe name…" onKeyDown={e=>e.key==="Enter"&&addRecipe()}/>
            <button className="btn btn-ghost" onClick={addRecipe}>+ Add Recipe</button>
          </div>
        </div>
      </div>

      {currentRecipe && (
        <>
          {/* Controls row: multiplier + food cost target */}
          <div className="controls-row">
            <div className="ctrl-card">
              <div className="ctrl-card-label">Portion Multiplier</div>
              <div className="multiplier-row">
                {[0.5,1,2,3,4].map(m=>(
                  <button key={m} className={`mult-btn ${multiplier===m?"active":""}`} onClick={()=>setMultiplier(m)}>×{m}</button>
                ))}
                <input className="if mult-custom" type="number" min="0.1" step="0.1"
                  value={multiplier} onChange={e=>setMultiplier(+e.target.value)} placeholder="Custom"/>
              </div>
            </div>
            <div className="ctrl-card">
              <div className="ctrl-card-label">Food Cost Target</div>
              <div className="fct-row">
                {[25,28,30,33,35].map(p=>(
                  <button key={p} className={`mult-btn ${foodCostPct===p?"active":""}`} onClick={()=>setFoodCostPct(p)}>{p}%</button>
                ))}
                <input className="if mult-custom" type="number" min="1" max="99"
                  value={foodCostPct} onChange={e=>setFoodCostPct(+e.target.value)} placeholder="%"/>
              </div>
            </div>
          </div>

          {/* Add ingredient */}
          <div className="card">
            <div className="card-head"><h2>Add Ingredient to "{currentRecipe.name}"</h2></div>
            <div className="card-body">
              <div className="type-toggle">
                <button className={`type-btn ${ingForm.type==="market"?"active":""}`} onClick={()=>setIngForm(p=>({...p,type:"market",recipeId:""}))}>
                  🛒 From Supermarket
                </button>
                <button className={`type-btn ${ingForm.type==="recipe"?"active":""}`} onClick={()=>setIngForm(p=>({...p,type:"recipe",name:""}))}>
                  📋 Sub-recipe
                </button>
              </div>
              <div className="grid-4 mt-8">
                {ingForm.type==="market" ? (
                  <div className="field full-2">
                    <label className="fl">Ingredient Name</label>
                    <input className="if" value={ingForm.name} onChange={e=>setIngForm(p=>({...p,name:e.target.value}))} placeholder="Match supermarket name exactly…"/>
                  </div>
                ) : (
                  <div className="field full-2">
                    <label className="fl">Choose Recipe</label>
                    <select className="sf" value={ingForm.recipeId} onChange={e=>setIngForm(p=>({...p,recipeId:e.target.value}))}>
                      <option value="">— select a recipe —</option>
                      {otherRecipes.map(r=><option key={r.id} value={r.id}>{r.name}</option>)}
                    </select>
                  </div>
                )}
                <div className="field">
                  <label className="fl">Qty used</label>
                  <input className="if" type="number" value={ingForm.qty} onChange={e=>setIngForm(p=>({...p,qty:e.target.value}))} placeholder="0"/>
                </div>
                <div className="field">
                  <label className="fl">Unit</label>
                  <UnitSelect value={ingForm.unit} onChange={v=>setIngForm(p=>({...p,unit:v}))}/>
                </div>
                <div className="field" style={{display:"flex",alignItems:"flex-end"}}>
                  <button className="btn btn-accent" onClick={addIngredient}>+ Add</button>
                </div>
              </div>
              {ingForm.type==="recipe"&&<p className="note">The cost of the sub-recipe portion is prorated by weight.</p>}
            </div>
          </div>

          {/* Ingredient list */}
          {currentRecipe.ingredients.length > 0 && (
            <div className="card">
              <div className="card-head"><h2>Ingredients × {multiplier}</h2></div>
              <table className="tbl">
                <thead><tr>
                  <th>Ingredient</th><th>Qty</th><th>Source</th><th>Waste</th><th>Cost ({currency.symbol})</th><th></th>
                </tr></thead>
                <tbody>
                  {recipeCosts.map(ing=>(
                    <tr key={ing.id}>
                      <td><strong>{ing.name}</strong></td>
                      <td className="muted">{ing.qty * multiplier} {UNIT_LABELS[ing.unit]}</td>
                      <td>
                        {ing.type==="recipe"
                          ? <Badge variant="gold">📋 Sub-recipe</Badge>
                          : ing.matched
                            ? <Badge variant="green">✓ Market</Badge>
                            : <Badge variant="red">⚠ Not found</Badge>
                        }
                      </td>
                      <td>
                        {ing.waste > 0
                          ? <span style={{color:"var(--red)",fontSize:"0.82rem"}}>🗑 {ing.waste}%</span>
                          : <span className="muted">—</span>
                        }
                      </td>
                      <td>
                        {ing.cost != null
                          ? <strong style={{color:"var(--green)"}}>{currency.symbol} {fmt(ing.cost * currency.rate)}</strong>
                          : <span className="muted">—</span>
                        }
                      </td>
                      <td><button className="icon-btn danger" onClick={()=>removeIngredient(ing.id)}>✕</button></td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          )}

          {/* Cost Summary */}
          <div className="summary-box">
            <div className="summary-header">
              <span className="summary-title">{currentRecipe.name}</span>
              <span className="summary-sub">×{multiplier} portion{multiplier!==1?"s":""} · {currency.code}</span>
            </div>
            <div className="summary-breakdown">
              {recipeCosts.map(ing=>(
                <div className="sb-row" key={ing.id}>
                  <span className="sb-name">
                    {ing.name}
                    <span className="sb-qty">{ing.qty * multiplier} {UNIT_LABELS[ing.unit]}</span>
                    {ing.waste>0&&<span className="sb-waste">🗑{ing.waste}%</span>}
                  </span>
                  <span className={`sb-cost ${ing.matched?"matched":"unmatched"}`}>
                    {ing.cost!=null ? `${currency.symbol} ${fmt(ing.cost * currency.rate)}` : "not found"}
                  </span>
                </div>
              ))}
            </div>
            <div className="summary-totals">
              <div className="st-row">
                <span>Total Dish Cost</span>
                <span className="st-val gold">{currency.symbol} {fmt(totalConverted)}</span>
              </div>
              <div className="st-row">
                <span>Food Cost Target</span>
                <span className="st-val">{foodCostPct}%</span>
              </div>
              <div className="st-row">
                <span>Suggested Selling Price</span>
                <span className="st-val highlight">{currency.symbol} {fmt(suggestedPrice)}</span>
              </div>
              <div className="st-row">
                <span>Gross Margin</span>
                <span className="st-val" style={{color: margin>=60?"#7ed9a5":margin>=40?"#f7e3a0":"#f07070"}}>{fmt(margin)}%</span>
              </div>
            </div>
            <button
              className={`btn btn-export ${!jspdfReady?"disabled":""}`}
              onClick={jspdfReady?onExportPDF:undefined}
            >
              {jspdfReady ? "⬇ Export PDF Report" : "Loading PDF engine…"}
            </button>
          </div>
        </>
      )}
    </div>
  );
}

// ─── Styles ───────────────────────────────────────────────────────────────────
const CSS = `
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap');

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#f5f1eb;
  --surface:#fff;
  --surface2:#f0ebe2;
  --border:#e3ddd3;
  --text:#1c1814;
  --text2:#7a7168;
  --accent:#c85218;
  --accent-soft:#f5e8e0;
  --green:#1e7a47;
  --green-soft:#e0f2ea;
  --red:#b53232;
  --red-soft:#fce8e8;
  --gold:#9a6e0a;
  --gold-soft:#fdf4dc;
  --radius:10px;
  --sh:0 2px 16px rgba(0,0,0,.07);
}
body{background:var(--bg);font-family:'Plus Jakarta Sans',sans-serif;color:var(--text);font-size:14px}
.app{max-width:960px;margin:0 auto;padding:0 16px 80px}

/* Topbar */
.topbar{display:flex;align-items:center;justify-content:space-between;padding:14px 0 10px}
.topbar-brand{display:flex;align-items:center;gap:8px}
.brand-icon{font-size:1.5rem}
.brand-name{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--text)}
.brand-name em{color:var(--accent);font-style:italic}
.topbar-controls{display:flex;align-items:center;gap:12px}
.ctrl-label{font-size:.72rem;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--text2);margin-right:6px}
.ctrl-select{padding:6px 10px;border:1.5px solid var(--border);border-radius:7px;font-family:'Plus Jakarta Sans',sans-serif;font-size:.85rem;background:var(--surface);color:var(--text);cursor:pointer;outline:none}
.ctrl-select:focus{border-color:var(--accent)}

/* Tabs */
.tabs{display:flex;gap:4px;border-bottom:2px solid var(--border);margin-bottom:20px}
.tab-btn{padding:10px 20px;border:none;background:none;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.88rem;font-weight:500;color:var(--text2);border-bottom:2px solid transparent;margin-bottom:-2px;transition:all .15s}
.tab-btn:hover{color:var(--text)}
.tab-btn.active{color:var(--accent);border-bottom-color:var(--accent);font-weight:600}

/* Cards */
.card{background:var(--surface);border-radius:var(--radius);border:1px solid var(--border);box-shadow:var(--sh);margin-bottom:16px;overflow:hidden}
.card-head{padding:13px 18px;background:var(--surface2);border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between}
.card-head h2{font-family:'Playfair Display',serif;font-size:1rem;color:var(--text)}
.card-body{padding:18px}
.count-badge{display:inline-block;background:var(--border);color:var(--text2);border-radius:20px;font-size:.72rem;padding:1px 7px;font-family:'Plus Jakarta Sans',sans-serif;font-weight:600;margin-left:6px}

/* Fields */
.fl{display:block;font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.04em;color:var(--text2);margin-bottom:4px}
.if,.sf{width:100%;padding:8px 11px;border:1.5px solid var(--border);border-radius:7px;font-family:'Plus Jakarta Sans',sans-serif;font-size:.85rem;color:var(--text);background:var(--surface);outline:none;transition:border-color .15s}
.if:focus,.sf:focus{border-color:var(--accent)}
.field{display:flex;flex-direction:column}
.full-2{grid-column:span 2}
.mt-8{margin-top:8px}

/* Grids */
.grid-6{display:grid;grid-template-columns:repeat(6,1fr);gap:10px;align-items:end}
.grid-4{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;align-items:end}
@media(max-width:640px){
  .grid-6,.grid-4{grid-template-columns:1fr 1fr}
  .full-2{grid-column:span 2}
}

/* Buttons */
.btn{padding:9px 16px;border:none;border-radius:7px;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.85rem;font-weight:600;transition:all .15s}
.btn-accent{background:var(--accent);color:#fff}
.btn-accent:hover{background:#b0461a}
.btn-ghost{background:var(--surface2);color:var(--text2);border:1.5px solid var(--border)}
.btn-ghost:hover{background:var(--border)}
.icon-btn{padding:5px 8px;background:none;border:none;cursor:pointer;color:var(--text2);border-radius:5px;font-size:.9rem;transition:all .15s}
.icon-btn.danger:hover{background:var(--red-soft);color:var(--red)}

/* Tables */
.tbl{width:100%;border-collapse:collapse}
.tbl th{text-align:left;font-size:.7rem;font-weight:600;color:var(--text2);text-transform:uppercase;letter-spacing:.04em;padding:9px 12px;border-bottom:1.5px solid var(--border)}
.tbl td{padding:10px 12px;border-bottom:1px solid var(--border);vertical-align:middle}
.tbl tr:last-child td{border-bottom:none}
.tbl tr:hover td{background:var(--surface2)}
.muted{color:var(--text2)}
.inline-input{padding:4px 7px;border:1.5px solid transparent;border-radius:5px;font-size:.85rem;font-family:'Plus Jakarta Sans',sans-serif;background:transparent;color:var(--text);width:100%;outline:none}
.inline-input:focus{border-color:var(--accent);background:var(--surface)}

/* Badges */
.badge{display:inline-block;padding:2px 9px;border-radius:20px;font-size:.73rem;font-weight:600}
.badge-green{background:var(--green-soft);color:var(--green)}
.badge-red{background:var(--red-soft);color:var(--red)}
.badge-gold{background:var(--gold-soft);color:var(--gold)}
.badge-gray{background:var(--surface2);color:var(--text2)}

/* Category filter */
.cat-filter{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:16px}
.cat-pill{padding:5px 13px;border-radius:20px;border:1.5px solid var(--border);background:var(--surface);cursor:pointer;font-size:.8rem;font-weight:500;color:var(--text2);transition:all .15s}
.cat-pill:hover{border-color:var(--accent);color:var(--accent)}
.cat-pill.active{background:var(--accent);border-color:var(--accent);color:#fff}

/* Recipe pills */
.recipe-pills{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
.recipe-pill-wrap{display:flex;align-items:center;border-radius:20px;overflow:hidden;border:1.5px solid var(--border);transition:all .15s}
.recipe-pill-wrap.active{border-color:var(--accent)}
.recipe-pill-btn{padding:7px 14px;background:none;border:none;cursor:pointer;font-size:.85rem;font-weight:500;color:var(--text2)}
.recipe-pill-wrap.active .recipe-pill-btn{color:var(--accent);font-weight:600}
.recipe-pill-del{padding:6px 8px;background:none;border:none;border-left:1px solid var(--border);cursor:pointer;color:var(--text2);font-size:.8rem;transition:all .15s}
.recipe-pill-del:hover{background:var(--red-soft);color:var(--red)}
.inline-add{display:flex;gap:8px}

/* Controls row */
.controls-row{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px}
@media(max-width:600px){.controls-row{grid-template-columns:1fr}}
.ctrl-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:14px 16px;box-shadow:var(--sh)}
.ctrl-card-label{font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.04em;color:var(--text2);margin-bottom:8px}
.multiplier-row,.fct-row{display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.mult-btn{padding:6px 12px;border:1.5px solid var(--border);border-radius:6px;background:var(--surface2);cursor:pointer;font-size:.82rem;font-weight:600;color:var(--text2);transition:all .15s}
.mult-btn:hover{border-color:var(--accent);color:var(--accent)}
.mult-btn.active{background:var(--accent);border-color:var(--accent);color:#fff}
.mult-custom{width:70px;flex-shrink:0}

/* Type toggle */
.type-toggle{display:flex;gap:8px;margin-bottom:12px}
.type-btn{padding:8px 16px;border:1.5px solid var(--border);border-radius:7px;background:var(--surface2);cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.85rem;font-weight:500;color:var(--text2);transition:all .15s}
.type-btn:hover{border-color:var(--accent)}
.type-btn.active{background:var(--accent-soft);border-color:var(--accent);color:var(--accent);font-weight:600}

/* Note */
.note{font-size:.78rem;color:var(--text2);background:var(--surface2);border-radius:6px;padding:7px 11px;margin-top:6px}

/* Summary box */
.summary-box{background:linear-gradient(140deg,#1c1814 0%,#2e2318 100%);color:#fff;border-radius:var(--radius);padding:24px;margin-top:4px}
.summary-header{display:flex;align-items:baseline;justify-content:space-between;margin-bottom:18px}
.summary-title{font-family:'Playfair Display',serif;font-size:1.3rem;color:#f5ead0}
.summary-sub{font-size:.8rem;color:rgba(255,255,255,.45)}
.summary-breakdown{border-bottom:1px solid rgba(255,255,255,.1);margin-bottom:16px;padding-bottom:4px}
.sb-row{display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid rgba(255,255,255,.06)}
.sb-row:last-child{border-bottom:none}
.sb-name{font-size:.88rem;color:rgba(255,255,255,.75);display:flex;align-items:center;gap:8px}
.sb-qty{font-size:.75rem;color:rgba(255,255,255,.35);margin-left:4px}
.sb-waste{font-size:.73rem;color:#f07070}
.sb-cost{font-size:.88rem;font-weight:600}
.sb-cost.matched{color:#7ed9a5}
.sb-cost.unmatched{color:#f0a070;font-style:italic}
.summary-totals{display:flex;flex-direction:column;gap:10px;margin-bottom:20px}
.st-row{display:flex;justify-content:space-between;align-items:baseline}
.st-row span:first-child{font-size:.82rem;color:rgba(255,255,255,.5);text-transform:uppercase;letter-spacing:.04em}
.st-val{font-size:1rem;font-weight:600;color:rgba(255,255,255,.8)}
.st-val.gold{font-family:'Playfair Display',serif;font-size:1.6rem;color:#f7e3a0}
.st-val.highlight{font-family:'Playfair Display',serif;font-size:1.4rem;color:#a8e6c0}
.btn-export{width:100%;padding:12px;background:rgba(255,255,255,.1);border:1.5px solid rgba(255,255,255,.2);border-radius:8px;color:#fff;cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;font-size:.9rem;font-weight:600;transition:all .2s;letter-spacing:.02em}
.btn-export:hover{background:rgba(255,255,255,.18);border-color:rgba(255,255,255,.4)}
.btn-export.disabled{opacity:.5;cursor:not-allowed}
`;

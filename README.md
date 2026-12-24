# guardrails.tsexport type Diet = 'veg' | 'jain' | 'eggetarian' | 'nonveg';
export type Profile = { userId: string; diet: Diet; allergens: string[]; budgetPaise: number };
// null means "not stated in the data" and is never read as safe.
export type Dish = { id: string; restaurantId: string; pricePaise: number;
  food: 'veg' | 'egg' | 'nonveg' | null; jain: boolean | null; allergens: string[] | null };
export type Line = { dish: Dish; qty: number };
export type Cart = { userId: string; version: number; lines: Line[] };
export type Confirmation = { id: string; userId: string; cartVersion: number; restaurantId: string;
  totalPaise: number; expiresAt: number; usedAt: number | null; approvals: number };

const GROUPS: Record<string, string[]> = {
  peanut: ['peanut', 'peanuts', 'groundnut', 'groundnuts'],
  treenut: ['treenut', 'tree nuts', 'cashew', 'almond', 'walnut', 'pistachio'],
  dairy: ['dairy', 'milk', 'lactose'], gluten: ['gluten', 'wheat'],
  egg: ['egg', 'eggs'], soy: ['soy', 'soya'], sesame: ['sesame'],
  fish: ['fish'], shellfish: ['shellfish', 'prawn', 'shrimp', 'crab'], mustard: ['mustard'],
};
function groupsOf(term: string): string[] | null {
  const t = term.trim().toLowerCase();
  if (t === 'nuts' || t === 'nut') return ['peanut', 'treenut'];
  const hit = Object.keys(GROUPS).find((g) => GROUPS[g].includes(t));
  return hit ? [hit] : null;
}

export function dishBlock(p: Profile, d: Dish): string | null {
  if (p.diet !== 'nonveg') {
    if (d.food === null) return 'diet information missing';
    if (d.food === 'nonveg' || (d.food === 'egg' && p.diet !== 'eggetarian')) return 'violates diet';
    if (p.diet === 'jain' && d.jain !== true) return 'not marked Jain friendly';
  }
  if (p.allergens.length === 0) return null;
  if (d.allergens === null) return 'allergen information missing';
  const avoid = new Set<string>();
  for (const a of p.allergens) {
    const g = groupsOf(a);
    if (!g) return `cannot check allergen "${a}"`;
    g.forEach((x) => avoid.add(x));
  }
  for (const a of d.allergens) {
    const g = groupsOf(a);
    if (!g) return `unrecognised dish allergen "${a}"`;
    if (g.some((x) => avoid.has(x))) return `contains ${a}`;
  }
  return null;
}

/** Items only; this core charges no fees. */
export function total(cart: Cart): number {
  return cart.lines.reduce((sum, { dish, qty }) => {
    if (!Number.isInteger(qty) || qty < 1) throw new Error('invalid quantity');
    if (!Number.isSafeInteger(dish.pricePaise) || dish.pricePaise < 0) throw new Error('invalid price');
    return sum + dish.pricePaise * qty;
  }, 0);
}

function assertOrderable(p: Profile, cart: Cart, open: boolean): void {
  if (cart.userId !== p.userId) throw new Error('not your cart');
  if (!open) throw new Error('restaurant is closed');
  if (cart.lines.length === 0) throw new Error('cart is empty');
  if (new Set(cart.lines.map((l) => l.dish.restaurantId)).size > 1) throw new Error('one restaurant per order');
  for (const { dish } of cart.lines) {
    const why = dishBlock(p, dish);
    if (why) throw new Error(`${dish.id}: ${why}`);
  }
}

export const TTL_MS = 5 * 60_000;
export function preview(p: Profile, cart: Cart, open: boolean, now: number, id: string) {
  assertOrderable(p, cart, open);
  const totalPaise = total(cart);
  const confirmation: Confirmation = { id, userId: p.userId, cartVersion: cart.version,
    restaurantId: cart.lines[0].dish.restaurantId, totalPaise, expiresAt: now + TTL_MS,
    usedAt: null, approvals: 0 };
  return { confirmation, overBudgetPaise: Math.max(0, totalPaise - p.budgetPaise),
    approvalsNeeded: totalPaise > 200_000 ? 2 : 1 };
}

const YES = /^(yes|yes please|yes,? place (the|my) order|confirm|place (the|my) order)[.!]?$/i;
/** Call with the human's own message, never with model or tool text. */
export function approve(c: Confirmation, userId: string, message: string): boolean {
  if (c.userId !== userId || !YES.test(message.trim())) return false;
  c.approvals += 1;
  return true;
}

/** A database version must do this in one transaction, with a conditional update on usedAt. */
export function consume(c: Confirmation | undefined, p: Profile, cart: Cart, open: boolean, now: number): number {
  if (!c || c.userId !== p.userId) throw new Error('unknown confirmation');
  if (c.usedAt !== null) throw new Error('confirmation already used');
  if (now >= c.expiresAt) throw new Error('confirmation expired');
  if (c.cartVersion !== cart.version) throw new Error('cart changed; preview again');
  assertOrderable(p, cart, open);
  const t = total(cart);
  if (t !== c.totalPaise || cart.lines[0].dish.restaurantId !== c.restaurantId) throw new Error('cart mismatch; preview again');
  if (c.approvals < (t > 200_000 ? 2 : 1)) throw new Error('user approval required');
  c.usedAt = now;
  return t;
}

export const STATUSES = ['PLACED', 'ACCEPTED', 'PREPARING', 'OUT_FOR_DELIVERY', 'DELIVERED', 'CANCELLED'] as const;
export type Status = (typeof STATUSES)[number];
/** Cancellation is allowed until cooking starts. */
export function canMove(from: Status, to: Status): boolean {
  if (to === 'CANCELLED') return from === 'PLACED' || from === 'ACCEPTED';
  if (from === 'CANCELLED') return false;
  return STATUSES.indexOf(to) === STATUSES.indexOf(from) + 1;
}

type Point = { lat: number; lon: number };
/** prep + haversine km at 20 km/h (3 min per km). Without a location: prep + 30, marked estimated. */
export function eta(prepMin: number, a: Point | null, b: Point | null) {
  if (!a || !b) return { minutes: prepMin + 30, estimated: true };
  const rad = Math.PI / 180;
  const h = Math.sin(((b.lat - a.lat) * rad) / 2) ** 2 +
    Math.cos(a.lat * rad) * Math.cos(b.lat * rad) * Math.sin(((b.lon - a.lon) * rad) / 2) ** 2;
  return { minutes: Math.ceil(prepMin + 2 * 6371 * Math.asin(Math.sqrt(h)) * 3), estimated: false };
}

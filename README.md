import React, { useState } from "react";

// Single-file React component built with TailwindCSS in mind.
// Default export the component so it can be previewed immediately.
// Replace placeholder images/videos and wire up real back-end endpoints as needed.

export default function FoodLineLanding() {
  const [form, setForm] = useState({
    product: "Tomato Paste",
    capacity: "500 kg/day",
    packaging: "Cans",
    budget: "< $50k",
    notes: "",
  });

  const [proposal, setProposal] = useState(null);
  const [sent, setSent] = useState(false);

  function handleChange(e) {
    const { name, value } = e.target;
    setForm((s) => ({ ...s, [name]: value }));
  }

  function generateProposal(e) {
    e.preventDefault();
    // Lightweight on-page "proposal generator" — replace with server logic if needed.
    const estMachines = {
      "Tomato Paste": ["Washer", "Pulper", "Evaporator", "Filling & Seamer", "Sterilizer"],
      "Peanut Butter": ["Roaster", "Sheller", "Grinder", "Refiner", "Filling Machine"],
      "Vegetables": ["Conveyor Washer", "Blancher", "Cooling Tunnel", "Sorter", "Filling/Packaging"],
      "Fruit Jam": ["Washer", "Crusher", "Cook Kettle", "Filler", "Labeler"],
    };

    const machines = estMachines[form.product] || ["Washer", "Mixer", "Filler"];

    setProposal({
      title: `${form.product} line — ${form.capacity}`,
      machines,
      footprint: form.capacity.includes("ton") || form.capacity.includes("t") ? "Industrial (10-50m²)" : "Small/Medium (5-20m²)",
      leadTime: form.budget === "> $200k" ? "8-12 weeks" : "12-20 weeks",
      estCostRange: form.budget,
      packaging: form.packaging,
    });
  }

  function submitContact(e) {
    e.preventDefault();
    // Here you'd call your API to create a lead. We'll just simulate success.
    setSent(true);
    setTimeout(() => setSent(false), 5000);
  }

  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      <header className="bg-white shadow">
        <div className="max-w-7xl mx-auto px-6 py-6 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-12 h-12 rounded-lg bg-gradient-to-br from-red-400 to-yellow-400 flex items-center justify-center text-white font-bold">FL</div>
            <div>
              <h1 className="text-xl font-semibold">FoodLine Solutions</h1>
              <p className="text-sm text-gray-500">Custom food processing lines — designed, sourced & commissioned.</p>
            </div>
          </div>
          <nav className="flex items-center gap-4">
            <a className="text-sm hover:underline" href="#how">How it works</a>
            <a className="text-sm hover:underline" href="#industries">Industries</a>
            <a className="text-sm hover:underline" href="#config">Configurator</a>
            <a className="inline-block bg-blue-600 text-white px-4 py-2 rounded-lg text-sm" href="#contact">Request Quote</a>
          </nav>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-6 py-12">
        {/* HERO */}
        <section className="grid lg:grid-cols-2 gap-8 items-center">
          <div>
            <h2 className="text-4xl font-extrabold leading-tight">From Harvest to Package — Your Product, Our Process</h2>
            <p className="mt-4 text-lg text-gray-600">Turn raw produce into shelf-ready products with custom-built processing lines. We match you with the right manufacturers, create a tailored layout, and manage installation & training.</p>

            <ul className="mt-6 grid sm:grid-cols-2 gap-3">
              <li className="bg-white p-4 rounded-lg shadow-sm">
                <strong>Turnkey Solutions</strong>
                <div className="text-sm text-gray-500">Sourcing, installation & commissioning.</div>
              </li>
              <li className="bg-white p-4 rounded-lg shadow-sm">
                <strong>Custom Layouts</strong>
                <div className="text-sm text-gray-500">Designed for your capacity & packaging.</div>
              </li>
              <li className="bg-white p-4 rounded-lg shadow-sm">
                <strong>Aftercare</strong>
                <div className="text-sm text-gray-500">Spare parts, training & technical support.</div>
              </li>
              <li className="bg-white p-4 rounded-lg shadow-sm">
                <strong>Global Sourcing</strong>
                <div className="text-sm text-gray-500">Trusted manufacturers & proven lines.</div>
              </li>
            </ul>

            <div className="mt-6 flex gap-3">
              <a href="#config" className="inline-block bg-green-600 text-white px-5 py-3 rounded-lg">Configure My Line</a>
              <a href="#contact" className="inline-block border border-gray-300 px-5 py-3 rounded-lg">Speak with an Expert</a>
            </div>
          </div>

          {/* Placeholder hero media */}
          <div className="rounded-lg overflow-hidden bg-white shadow">
            <div className="w-full h-64 flex items-center justify-center text-gray-400">[Hero video / animation placeholder]</div>
          </div>
        </section>

        {/* HOW IT WORKS */}
        <section id="how" className="mt-12">
          <h3 className="text-2xl font-bold">How it works</h3>
          <div className="mt-6 grid md:grid-cols-4 gap-4">
            <div className="bg-white p-6 rounded-lg shadow-sm">
              <div className="text-xl font-semibold">1. Consultation</div>
              <p className="text-sm text-gray-500 mt-2">Tell us your product, capacity and budget. We'll map requirements.</p>
            </div>
            <div className="bg-white p-6 rounded-lg shadow-sm">
              <div className="text-xl font-semibold">2. Design & Quote</div>
              <p className="text-sm text-gray-500 mt-2">Layout, bill of equipment, timeline and budget.</p>
            </div>
            <div className="bg-white p-6 rounded-lg shadow-sm">
              <div className="text-xl font-semibold">3. Manufacturing</div>
              <p className="text-sm text-gray-500 mt-2">We coordinate with manufacturers and manage delivery.</p>
            </div>
            <div className="bg-white p-6 rounded-lg shadow-sm">
              <div className="text-xl font-semibold">4. Commissioning</div>
              <p className="text-sm text-gray-500 mt-2">Installation, testing, staff training and warranty handover.</p>
            </div>
          </div>
        </section>

        {/* INDUSTRIES */}
        <section id="industries" className="mt-12">
          <h3 className="text-2xl font-bold">Industries we serve</h3>
          <div className="mt-6 grid md:grid-cols-3 gap-6">
            {[
              { title: "Tomato Processing", desc: "Paste, puree, concentrate lines — washers to fillers." },
              { title: "Peanut & Nut Lines", desc: "Roasting, shelling, grinding and refining." },
              { title: "Vegetables & Fruit", desc: "Washing, blanching, sorting, packing." },
            ].map((i) => (
              <div key={i.title} className="bg-white p-6 rounded-lg shadow-sm">
                <h4 className="font-semibold">{i.title}</h4>
                <p className="text-sm text-gray-500 mt-2">{i.desc}</p>
                <div className="mt-4">
                  <a className="text-sm text-blue-600 hover:underline" href="#config">Get a tailored layout</a>
                </div>
              </div>
            ))}
          </div>
        </section>

        {/* CONFIGURATOR */}
        <section id="config" className="mt-12 grid lg:grid-cols-2 gap-8 items-start">
          <div>
            <h3 className="text-2xl font-bold">Line Configurator</h3>
            <p className="text-gray-600 mt-2">Quickly describe your needs and get an instant preliminary layout and parts list.</p>

            <form onSubmit={generateProposal} className="mt-6 space-y-4 bg-white p-6 rounded-lg shadow-sm">
              <label className="block">
                <span className="text-sm font-medium">Product</span>
                <select name="product" value={form.product} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200">
                  <option>Tomato Paste</option>
                  <option>Peanut Butter</option>
                  <option>Vegetables</option>
                  <option>Fruit Jam</option>
                </select>
              </label>

              <label className="block">
                <span className="text-sm font-medium">Target capacity</span>
                <select name="capacity" value={form.capacity} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200">
                  <option>100 kg/day</option>
                  <option>500 kg/day</option>
                  <option>1 ton/day</option>
                  <option>5 ton/day</option>
                </select>
              </label>

              <label className="block">
                <span className="text-sm font-medium">Packaging</span>
                <select name="packaging" value={form.packaging} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200">
                  <option>Cans</option>
                  <option>Jars</option>
                  <option>Pouches</option>
                  <option>Bulk Totes</option>
                </select>
              </label>

              <label className="block">
                <span className="text-sm font-medium">Budget range</span>
                <select name="budget" value={form.budget} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200">
                  <option>{"< $50k"}</option>
                  <option>$50k - $200k</option>
                  <option>{"> $200k"}</option>
                </select>
              </label>

              <label className="block">
                <span className="text-sm font-medium">Notes / special requirements</span>
                <textarea name="notes" value={form.notes} onChange={handleChange} className="mt-1 block w-full rounded-md border-gray-200" rows={3} />
              </label>

              <div className="flex gap-3">
                <button className="bg-green-600 text-white px-4 py-2 rounded-lg" type="submit">Generate Proposal</button>
                <button className="border px-4 py-2 rounded-lg" type="button" onClick={() => window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' })}>Contact Sales</button>
              </div>
            </form>

            {proposal && (
              <div className="mt-6 bg-white p-6 rounded-lg shadow-sm">
                <h4 className="font-semibold">Preliminary Proposal</h4>
                <p className="text-sm text-gray-500 mt-2">{proposal.title}</p>
                <ul className="mt-3 list-disc pl-5 text-sm text-gray-700">
                  {proposal.machines.map((m) => (
                    <li key={m}>{m}</li>
                  ))}
                </ul>

                <div className="mt-4 text-sm text-gray-600">
                  <div><strong>Estimated footprint:</strong> {proposal.footprint}</div>
                  <div><strong>Estimated lead time:</strong> {proposal.leadTime}</div>
                  <div><strong>Packaging:</strong> {proposal.packaging}</div>
                  <div className="mt-4">Want this as a PDF and a detailed quote? Fill the contact form and we'll prepare full drawings & BOQ.</div>
                </div>
              </div>
            )}
          </div>

          {/* CONTACT */}
          <aside id="contact" className="sticky top-20">
            <div className="bg-white p-6 rounded-lg shadow-sm">
              <h4 className="text-lg font-semibold">Request a Quote</h4>
              <p className="text-sm text-gray-500 mt-2">We respond to new enquiries within 48 hours. Provide basic contacts and we'll take it from there.</p>

              <form onSubmit={submitContact} className="mt-4 space-y-3">
                <input required name="company" placeholder="Company name" className="w-full rounded-md border-gray-200 p-2" />
                <input required name="name" placeholder="Your name" className="w-full rounded-md border-gray-200 p-2" />
                <input required name="email" type="email" placeholder="Email" className="w-full rounded-md border-gray-200 p-2" />
                <input name="phone" placeholder="Phone (optional)" className="w-full rounded-md border-gray-200 p-2" />
                <textarea name="message" placeholder="Short message (product, capacity, location)" className="w-full rounded-md border-gray-200 p-2" rows={3} />

                <div className="flex items-center gap-2">
                  <button className="bg-blue-600 text-white px-4 py-2 rounded-lg" type="submit">Send Inquiry</button>
                  {sent && <span className="text-sm text-green-600">Sent—thanks! We'll reply shortly.</span>}
                </div>
              </form>
            </div>

            <div className="mt-6 text-sm text-gray-600">
              <h5 className="font-semibold">Why work with us?</h5>
              <ul className="list-disc pl-5 mt-2">
                <li>Single point of contact for complex projects</li>
                <li>Technical pre-screening of manufacturers</li>
                <li>Local commissioning & training options</li>
              </ul>
            </div>
          </aside>
        </section>

        {/* FOOTER */}
        <footer className="mt-12 py-8 text-sm text-gray-500">
          <div className="border-t pt-6">
            <div className="flex flex-col md:flex-row md:justify-between md:items-center gap-4">
              <div>© {new Date().getFullYear()} FoodLine Solutions — All rights reserved.</div>
              <div className="flex gap-4">
                <a className="hover:underline">Privacy</a>
                <a className="hover:underline">Terms</a>
                <a className="hover:underline">Contact</a>
              </div>
            </div>
          </div>
        </footer>
      </main>
    </div>
  );
}

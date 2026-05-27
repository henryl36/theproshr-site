export default function TheProsHomeRenovationsWebsite() {
  const reviews = [
    {
      text: 'Amazing craftsmanship and communication from start to finish. Our kitchen looks incredible.',
      author: 'Google Review',
    },
    {
      text: 'Professional, fast, and honest. The bathroom renovation exceeded expectations.',
      author: 'Verified Customer',
    },
    {
      text: 'The team transformed our basement beautifully. Highly recommended.',
      author: 'Happy Homeowner',
    },
  ]

  const services = [
    'Kitchen Remodeling',
    'Bathroom Renovations',
    'Basement Finishing',
    'Flooring Installation',
    'Painting & Drywall',
    'Full Home Renovations',
  ]

  return (
    <div className="bg-black text-white min-h-screen overflow-x-hidden">
      {/* Header */}
      <header className="sticky top-0 z-50 bg-black/80 backdrop-blur border-b border-red-900">
        <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <div className="h-14 w-14 rounded-full bg-gradient-to-br from-red-600 to-yellow-500 shadow-lg"></div>
            <div>
              <h1 className="text-2xl font-black tracking-wide text-red-500">
                THE PROS HOME RENOVATIONS
              </h1>
              <p className="text-xs text-gray-400 uppercase tracking-[0.2em]">
                New Jersey Remodeling Experts
              </p>
            </div>
          </div>

          <nav className="hidden md:flex gap-8 text-sm font-semibold uppercase tracking-wide">
            <a href="#services" className="hover:text-red-500 transition">Services</a>
            <a href="#projects" className="hover:text-red-500 transition">Projects</a>
            <a href="#reviews" className="hover:text-red-500 transition">Reviews</a>
            <a href="#contact" className="hover:text-red-500 transition">Contact</a>
          </nav>

          <a
            href="tel:8627636034"
            className="bg-red-600 hover:bg-red-500 transition px-5 py-3 rounded-2xl font-bold shadow-xl"
          >
            Call Now
          </a>
        </div>
      </header>

      {/* Hero */}
      <section className="relative min-h-[90vh] flex items-center bg-gradient-to-br from-black via-gray-950 to-red-950 overflow-hidden">
        <div className="absolute inset-0 opacity-20 bg-[radial-gradient(circle_at_top_right,_red,_transparent_35%)]"></div>

        <div className="max-w-7xl mx-auto px-6 py-24 grid lg:grid-cols-2 gap-16 items-center relative z-10">
          <div>
            <div className="inline-flex items-center gap-2 bg-red-950/70 border border-red-500 px-4 py-2 rounded-full text-sm font-semibold mb-6 text-red-300">
              Serving All Of New Jersey
            </div>

            <h1 className="text-6xl lg:text-7xl font-black leading-none mb-6">
              BUILD YOUR
              <span className="block text-red-500 drop-shadow-[0_0_20px_rgba(255,0,0,0.6)]">
                DREAM HOME
              </span>
            </h1>

            <p className="text-xl text-gray-300 mb-10 leading-relaxed max-w-2xl">
              Premium home renovations, kitchen remodeling, bathrooms, flooring,
              basements, and full transformations throughout New Jersey.
            </p>

            <div className="flex flex-wrap gap-4">
              <a
                href="#contact"
                className="bg-red-600 hover:bg-red-500 transition px-8 py-4 rounded-2xl text-lg font-bold shadow-2xl"
              >
                Get Free Estimate
              </a>

              <a
                href="https://www.tiktok.com/@theproshomerenovations"
                target="_blank"
                className="border border-red-500 hover:bg-red-500/10 transition px-8 py-4 rounded-2xl text-lg font-bold"
              >
                Watch Projects
              </a>
            </div>

            <div className="grid grid-cols-3 gap-6 mt-14">
              <div>
                <h3 className="text-4xl font-black text-red-500">500+</h3>
                <p className="text-gray-400">Projects</p>
              </div>
              <div>
                <h3 className="text-4xl font-black text-red-500">5★</h3>
                <p className="text-gray-400">Customer Reviews</p>
              </div>
              <div>
                <h3 className="text-4xl font-black text-red-500">NJ</h3>
                <p className="text-gray-400">Serving Statewide</p>
              </div>
            </div>
          </div>

          <div className="relative">
            <div className="absolute inset-0 blur-3xl bg-red-700/30 rounded-full"></div>

            <div className="relative bg-gradient-to-br from-gray-900 to-black border border-red-900 rounded-[2rem] p-8 shadow-[0_0_60px_rgba(255,0,0,0.25)]">
              <div className="aspect-video rounded-3xl overflow-hidden border border-red-800 bg-black flex items-center justify-center">
                <iframe
                  className="w-full h-full"
                  src="https://www.youtube.com/embed/dQw4w9WgXcQ"
                  title="Project Showcase"
                  allowFullScreen
                ></iframe>
              </div>

              <div className="mt-8 grid grid-cols-2 gap-4">
                <div className="bg-red-950/40 border border-red-900 rounded-2xl p-5">
                  <p className="text-gray-400 text-sm">Main Service Area</p>
                  <h3 className="text-xl font-bold">Monroe Township</h3>
                </div>

                <div className="bg-red-950/40 border border-red-900 rounded-2xl p-5">
                  <p className="text-gray-400 text-sm">Top Specialty</p>
                  <h3 className="text-xl font-bold">Luxury Renovations</h3>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="py-28 bg-black">
        <div className="max-w-7xl mx-auto px-6">
          <div className="text-center mb-20">
            <h2 className="text-5xl font-black mb-6">
              PREMIUM <span className="text-red-500">SERVICES</span>
            </h2>
            <p className="text-gray-400 max-w-3xl mx-auto text-lg">
              High-end renovation solutions designed to increase beauty,
              comfort, and value.
            </p>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            {services.map((service, idx) => (
              <div
                key={idx}
                className="group bg-gradient-to-br from-gray-950 to-black border border-red-900 rounded-[2rem] p-8 hover:border-red-500 hover:-translate-y-2 transition-all duration-300 shadow-xl"
              >
                <div className="h-16 w-16 rounded-2xl bg-red-600 mb-8 shadow-[0_0_30px_rgba(255,0,0,0.5)]"></div>
                <h3 className="text-3xl font-black mb-4 group-hover:text-red-500 transition">
                  {service}
                </h3>
                <p className="text-gray-400 leading-relaxed">
                  Expert craftsmanship and premium finishes tailored to your home.
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Gallery */}
      <section id="projects" className="py-28 bg-gradient-to-b from-black to-gray-950">
        <div className="max-w-7xl mx-auto px-6">
          <div className="flex flex-col lg:flex-row lg:items-end lg:justify-between gap-8 mb-16">
            <div>
              <h2 className="text-5xl font-black mb-4">
                RECENT <span className="text-red-500">PROJECTS</span>
              </h2>
              <p className="text-gray-400 text-lg max-w-2xl">
                Inspired by your real Google Business and TikTok renovation content.
              </p>
            </div>

            <a
              href="https://www.facebook.com/TheProsHomeRenovations/"
              target="_blank"
              className="border border-red-700 px-6 py-4 rounded-2xl hover:bg-red-600 transition font-bold"
            >
              Follow On Facebook
            </a>
          </div>

          <div className="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            {[1, 2, 3, 4, 5, 6].map((item) => (
              <div
                key={item}
                className="group aspect-square rounded-[2rem] overflow-hidden bg-gradient-to-br from-red-900 to-black border border-red-950 relative"
              >
                <div className="absolute inset-0 bg-black/40 group-hover:bg-black/10 transition"></div>
                <div className="absolute bottom-6 left-6 z-10">
                  <h3 className="text-2xl font-black">Renovation Project</h3>
                  <p className="text-gray-300">NJ Home Transformation</p>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Reviews */}
      <section id="reviews" className="py-28 bg-black">
        <div className="max-w-7xl mx-auto px-6">
          <div className="text-center mb-20">
            <h2 className="text-5xl font-black mb-6">
              CLIENT <span className="text-red-500">REVIEWS</span>
            </h2>
            <p className="text-gray-400 text-lg">
              Trusted by homeowners throughout New Jersey.
            </p>
          </div>

          <div className="grid lg:grid-cols-3 gap-8">
            {reviews.map((review, idx) => (
              <div
                key={idx}
                className="bg-gradient-to-br from-gray-950 to-black border border-red-900 rounded-[2rem] p-8 shadow-2xl"
              >
                <div className="text-red-500 text-3xl mb-6">★★★★★</div>
                <p className="text-gray-300 leading-relaxed text-lg mb-8">
                  “{review.text}”
                </p>
                <div>
                  <h4 className="font-bold text-xl">{review.author}</h4>
                  <p className="text-gray-500">Google Business Profile</p>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* CTA */}
      <section id="contact" className="py-28 bg-gradient-to-br from-red-950 via-black to-black">
        <div className="max-w-5xl mx-auto px-6">
          <div className="bg-black/60 border border-red-800 rounded-[2.5rem] p-12 lg:p-20 shadow-[0_0_80px_rgba(255,0,0,0.25)] text-center">
            <h2 className="text-6xl font-black mb-6 leading-tight">
              READY TO
              <span className="block text-red-500">RENOVATE?</span>
            </h2>

            <p className="text-xl text-gray-300 max-w-2xl mx-auto mb-10">
              Contact The Pros Home Renovations today for your free estimate.
            </p>

            <div className="flex flex-wrap justify-center gap-6 mb-10">
              <a
                href="tel:8627636034"
                className="bg-red-600 hover:bg-red-500 transition px-8 py-5 rounded-2xl text-xl font-black shadow-2xl"
              >
                Call (862) 763-6034
              </a>

              <a
                href="mailto:theproshomerenovations@gmail.com"
                className="border border-red-700 hover:bg-red-700/10 transition px-8 py-5 rounded-2xl text-xl font-black"
              >
                Email Us
              </a>
            </div>

            <div className="flex flex-wrap justify-center gap-4 text-gray-400 text-sm uppercase tracking-wide font-semibold">
              <span>Monroe Township</span>
              <span>•</span>
              <span>Freehold</span>
              <span>•</span>
              <span>West Windsor</span>
              <span>•</span>
              <span>All New Jersey</span>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-red-950 bg-black py-10">
        <div className="max-w-7xl mx-auto px-6 flex flex-col lg:flex-row justify-between gap-8 items-center">
          <div>
            <h3 className="text-2xl font-black text-red-500">
              THE PROS HOME RENOVATIONS
            </h3>
            <p className="text-gray-500 mt-2">
              Premium Remodeling & Renovation Services Across New Jersey.
            </p>
          </div>

          <div className="flex gap-6 text-gray-400 font-semibold">
            <a href="https://www.facebook.com/TheProsHomeRenovations/" target="_blank" className="hover:text-red-500 transition">
              Facebook
            </a>
            <a href="https://www.tiktok.com/@theproshomerenovations" target="_blank" className="hover:text-red-500 transition">
              TikTok
            </a>
            <a href="mailto:theproshomerenovations@gmail.com" className="hover:text-red-500 transition">
              Email
            </a>
          </div>
        </div>
      </footer>
    </div>
  )
}


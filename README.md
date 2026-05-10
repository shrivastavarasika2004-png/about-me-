# about-me-
introduction to me 
export default function Portfolio() {
  return (
    <div className="min-h-screen bg-gray-100 text-gray-900 p-6">
      <div className="max-w-5xl mx-auto space-y-8">
        {/* Hero Section */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h1 className="text-5xl font-bold mb-4">Rasika Shrivastava</h1>
          <p className="text-xl text-gray-600 mb-6">
            Administrative & Accounts Professional | Quick Learner | Leadership Enthusiast
          </p>
          <div className="grid md:grid-cols-2 gap-4 text-lg">
            <div>
              <p><strong>Phone:</strong> 9769171204</p>
              <p><strong>Email:</strong> shrivastavarasika2004@gmail.com</p>
              <p><strong>Location:</strong> Mumbai, Maharashtra</p>
            </div>
            <div>
              <p><strong>Skills:</strong> Tally Prime, Basic Taxation</p>
              <p><strong>Specialization:</strong> Income Tax Registration</p>
              <p><strong>Strengths:</strong> Adaptive, Team Leadership, Fast Learning</p>
            </div>
          </div>
        </section>
        {/* About */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-4">About Me</h2>
          <p className="text-lg leading-relaxed text-gray-700">
            Motivated and detail-oriented graduate with strong leadership abilities and
            hands-on knowledge of accounting, taxation, and administrative tasks.
            Passionate about learning new technologies and improving operational
            efficiency. Known for adaptability, communication skills, and working
            effectively in team environments.
          </p>
        </section>
        {/* Education */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-6">Education</h2>
          <div className="border-l-4 border-black pl-6 space-y-4">
            <div>
              <h3 className="text-xl font-semibold">Graduation</h3>
              <p className="text-gray-600">Graduated / Awaiting Documents</p>
            </div>
            <div>
              <h3 className="text-xl font-semibold">12th Standard</h3>
              <p className="text-gray-600">Completed</p>
            </div>
          </div>
        </section>
        {/* Certifications */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-6">Certifications</h2>
          <div className="grid md:grid-cols-2 gap-6">
            <div className="border rounded-2xl p-5">
              <h3 className="font-semibold text-xl">IBM Certification</h3>
              <p className="text-gray-600 mt-2">Professional certification in technology and skill development.</p>
            </div>
            <div className="border rounded-2xl p-5">
              <h3 className="font-semibold text-xl">Data Science Certification</h3>
              <p className="text-gray-600 mt-2">Completed from a private institute with foundational analytics knowledge.</p>
            </div>
            <div className="border rounded-2xl p-5 md:col-span-2">
              <h3 className="font-semibold text-xl">Additional Certifications</h3>
              <p className="text-gray-600 mt-2">Total 12 certifications including accounting, taxation, leadership, and professional development programs.</p>
            </div>
          </div>
        </section>
        {/* Leadership */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-6">Leadership & Achievements</h2>
          <div className="space-y-4 text-lg text-gray-700">
            <div className="border rounded-2xl p-5">
              <h3 className="font-semibold text-xl">Sports Club HOD & Secretary</h3>
              <p>Managed club activities, coordinated events, and led student teams.</p>
            </div>
            <div className="border rounded-2xl p-5">
              <h3 className="font-semibold text-xl">Gold Medal - Best Leadership</h3>
              <p>Recognized for leadership excellence, coordination, and team management.</p>
            </div>
          </div>
        </section>
        {/* Skills */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-6">Professional Skills</h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
            {[
              'Tally Prime',
              'Taxation Basics',
              'Income Tax Registration',
              'Administrative Tasks',
              'Communication',
              'Leadership',
              'Team Coordination',
              'Quick Learning'
            ].map((skill) => (
              <div
                key={skill}
                className="bg-black text-white text-center py-3 rounded-2xl shadow"
              >
                {skill}
              </div>
            ))}
          </div>
        </section>
        {/* Career Objective */}
        <section className="bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-semibold mb-4">Career Objective</h2>
          <p className="text-lg text-gray-700 leading-relaxed">
            Seeking an opportunity to contribute to a professional organization where I
            can utilize my accounting, administrative, and leadership skills while
            continuously learning and growing in my career.
          </p>
        </section>
        {/* Footer */}
        <footer className="text-center py-8 text-gray-600">
          <p>© 2026 Rasika Shrivastava | Professional Portfolio</p>
        </footer>
      </div>
    </div>
  );
}

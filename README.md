# my-prtfolio
import React from 'react';
import { 
  Mail, 
  Phone, 
  MapPin, 
  Github, 
  ExternalLink, 
  Terminal, 
  MessageSquare, 
  BrainCircuit, 
  Gamepad2, 
  ChevronRight,
  BookOpen,
  Code
} from 'lucide-react';

export default function App() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-800 font-sans selection:bg-blue-200">
      
      {/* Navigation */}
      <nav className="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-200">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="flex justify-between h-16 items-center">
            <span className="font-bold text-xl tracking-tight text-blue-900">
              MK<span className="text-blue-500">.</span>
            </span>
            <div className="hidden sm:flex space-x-8">
              <a href="#about" className="text-gray-600 hover:text-blue-600 font-medium transition-colors">About</a>
              <a href="#skills" className="text-gray-600 hover:text-blue-600 font-medium transition-colors">Skills</a>
              <a href="#projects" className="text-gray-600 hover:text-blue-600 font-medium transition-colors">Projects</a>
              <a href="#contact" className="text-gray-600 hover:text-blue-600 font-medium transition-colors">Contact</a>
            </div>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="pt-24 pb-16 px-4 sm:px-6 lg:px-8 max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-12">
        <div className="md:w-2/3 space-y-6">
          <div className="inline-flex items-center px-3 py-1 rounded-full bg-blue-100 text-blue-800 text-sm font-semibold tracking-wide">
            <BrainCircuit className="w-4 h-4 mr-2" />
            B.Tech AI & ML Student
          </div>
          <h1 className="text-5xl md:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
            Hi, I'm <br />
            <span className="text-transparent bg-clip-text bg-gradient-to-r from-blue-600 to-indigo-600">
              Muhammed Khazim
            </span>
          </h1>
          <p className="text-xl text-gray-600 max-w-2xl leading-relaxed">
            I'm a passionate Artificial Intelligence and Machine Learning student at Mentor College. 
            I love combining code and creativity to build interesting projects and solve problems.
          </p>
          <div className="flex flex-wrap gap-4 pt-4">
            <a href="#projects" className="px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white rounded-lg font-medium transition-all shadow-md shadow-blue-200 flex items-center">
              View My Work <ChevronRight className="w-4 h-4 ml-1" />
            </a>
            <a href="#contact" className="px-6 py-3 bg-white border border-gray-300 hover:bg-gray-50 text-gray-700 rounded-lg font-medium transition-all flex items-center">
              Contact Me
            </a>
          </div>
        </div>
        
        {/* Abstract shape representing AI/Tech in place of a photo */}
        <div className="md:w-1/3 flex justify-center">
          <div className="relative w-64 h-64 md:w-80 md:h-80">
            <div className="absolute inset-0 bg-gradient-to-br from-blue-400 to-indigo-500 rounded-full blur-3xl opacity-30 animate-pulse"></div>
            <div className="absolute inset-4 bg-gradient-to-br from-white to-blue-50 rounded-full border border-white shadow-xl flex items-center justify-center">
              <BrainCircuit className="w-32 h-32 text-blue-600 opacity-80" />
            </div>
          </div>
        </div>
      </section>

      {/* About & Education Section */}
      <section id="about" className="py-16 bg-white">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <h2 className="text-3xl font-bold text-gray-900 mb-6 flex items-center">
                <BookOpen className="w-8 h-8 mr-3 text-blue-500" />
                Education & Background
              </h2>
              <p className="text-gray-600 text-lg mb-6 leading-relaxed">
                Currently pursuing my Bachelor of Technology (B.Tech) in Artificial Intelligence and Machine Learning at <strong>Mentor College</strong>. 
                I am building a strong foundation in modern technologies and eager to apply my skills to real-world applications.
              </p>
              <div className="bg-gray-50 p-6 rounded-xl border border-gray-100 shadow-sm">
                <h3 className="font-semibold text-gray-900 mb-4 flex items-center">
                  <MapPin className="w-5 h-5 mr-2 text-red-500" /> Location Details
                </h3>
                <address className="not-italic text-gray-600 space-y-1">
                  <p>Pezhakkappilly Yemaniyya</p>
                  <p>Muvattupuzha, Ernakulam</p>
                  <p>Kerala, India</p>
                  <p className="font-medium mt-2 pt-2 border-t border-gray-200">PIN: 686673</p>
                </address>
              </div>
            </div>
            
            {/* Skills Section */}
            <div id="skills" className="bg-slate-900 text-white p-8 rounded-2xl shadow-xl">
              <h2 className="text-2xl font-bold mb-6">Core Skills</h2>
              <div className="space-y-6">
                <div>
                  <div className="flex items-center mb-2">
                    <Terminal className="w-5 h-5 mr-3 text-green-400" />
                    <h3 className="font-semibold text-lg">Python Basics</h3>
                  </div>
                  <p className="text-slate-400 text-sm ml-8">Completed foundational training in Python. Ready to tackle scripts, data handling, and beginning AI/ML concepts.</p>
                </div>
                
                <div>
                  <div className="flex items-center mb-2">
                    <MessageSquare className="w-5 h-5 mr-3 text-blue-400" />
                    <h3 className="font-semibold text-lg">English Communication</h3>
                  </div>
                  <p className="text-slate-400 text-sm ml-8">Good command over written and spoken English, enabling smooth collaboration, clear documentation, and effective teamwork.</p>
                </div>
                
                <div>
                  <div className="flex items-center mb-2">
                    <BrainCircuit className="w-5 h-5 mr-3 text-purple-400" />
                    <h3 className="font-semibold text-lg">AI / ML Student</h3>
                  </div>
                  <p className="text-slate-400 text-sm ml-8">Actively learning algorithms, neural networks, and data processing techniques through my B.Tech curriculum at Mentor College.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Projects Section */}
      <section id="projects" className="py-20 bg-gray-50">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="text-center mb-12">
            <h2 className="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Featured Projects</h2>
            <div className="w-20 h-1 bg-blue-600 mx-auto rounded-full"></div>
          </div>
          
          <div className="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            {/* Primary Project - Neon Circuit (Green Background as requested) */}
            <div className="bg-emerald-600 text-white rounded-2xl p-8 shadow-xl hover:shadow-2xl hover:-translate-y-2 transition-all duration-300 relative overflow-hidden group">
              <div className="absolute top-0 right-0 p-32 bg-emerald-500 rounded-full blur-3xl opacity-50 -mr-16 -mt-16 group-hover:bg-emerald-400 transition-colors"></div>
              
              <div className="relative z-10">
                <div className="w-14 h-14 bg-emerald-800/50 rounded-xl flex items-center justify-center mb-6 backdrop-blur-sm border border-emerald-400/30">
                  <Gamepad2 className="w-8 h-8 text-emerald-100" />
                </div>
                <h3 className="text-3xl font-extrabold mb-3 tracking-tight">Neon Circuit</h3>
                <p className="text-emerald-100 text-lg mb-8 leading-relaxed">
                  An engaging, interactive web-based game. This project highlights my ability to create fun user experiences and work with logic and interface design.
                </p>
                
                <a 
                  href="https://cosmic-drive-champs.lovable.app" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  className="inline-flex items-center px-5 py-2.5 bg-white text-emerald-700 font-bold rounded-lg hover:bg-emerald-50 transition-colors"
                >
                  Play Neon Circuit
                  <ExternalLink className="w-4 h-4 ml-2" />
                </a>
              </div>
            </div>

            {/* Placeholder for future project */}
            <div className="bg-white rounded-2xl p-8 shadow-md border border-gray-100 flex flex-col justify-center items-center text-center">
              <div className="w-16 h-16 bg-gray-100 rounded-full flex items-center justify-center mb-4">
                <Code className="w-8 h-8 text-gray-400" />
              </div>
              <h3 className="text-xl font-bold text-gray-800 mb-2">More Coming Soon</h3>
              <p className="text-gray-500">
                Currently working on new AI & ML focused projects as part of my B.Tech curriculum.
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="py-20 bg-white">
        <div className="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div className="bg-blue-600 rounded-3xl overflow-hidden shadow-2xl relative">
            {/* Decorative background elements */}
            <div className="absolute top-0 right-0 -mt-20 -mr-20 w-80 h-80 bg-blue-500 rounded-full blur-3xl opacity-50"></div>
            <div className="absolute bottom-0 left-0 -mb-20 -ml-20 w-64 h-64 bg-indigo-500 rounded-full blur-3xl opacity-50"></div>
            
            <div className="relative z-10 p-10 md:p-16 text-center text-white">
              <h2 className="text-3xl md:text-4xl font-bold mb-6">Let's Connect</h2>
              <p className="text-blue-100 text-lg mb-10 max-w-2xl mx-auto">
                Whether you want to discuss a project, talk about AI/ML, or just say hi, my inbox is open!
              </p>
              
              <div className="flex flex-col md:flex-row justify-center items-center gap-6 md:gap-12">
                
                <a href="tel:9961710191" className="flex flex-col items-center group cursor-pointer">
                  <div className="w-14 h-14 bg-white/10 rounded-full flex items-center justify-center mb-3 group-hover:bg-white/20 transition-colors backdrop-blur-sm border border-white/20">
                    <Phone className="w-6 h-6 text-white" />
                  </div>
                  <span className="font-semibold text-lg">+91 9961710191</span>
                  <span className="text-blue-200 text-sm">Call Me</span>
                </a>

                <a href="mailto:kachukasim755@gmail.com" className="flex flex-col items-center group cursor-pointer">
                  <div className="w-14 h-14 bg-white/10 rounded-full flex items-center justify-center mb-3 group-hover:bg-white/20 transition-colors backdrop-blur-sm border border-white/20">
                    <Mail className="w-6 h-6 text-white" />
                  </div>
                  <span className="font-semibold text-lg truncate max-w-[200px]" title="kachukasim755@gmail.com">kachukasim755@gmail.com</span>
                  <span className="text-blue-200 text-sm">Primary Email</span>
                </a>

                <a href="https://github.com" target="_blank" rel="noopener noreferrer" className="flex flex-col items-center group cursor-pointer">
                  <div className="w-14 h-14 bg-white/10 rounded-full flex items-center justify-center mb-3 group-hover:bg-white/20 transition-colors backdrop-blur-sm border border-white/20">
                    <Github className="w-6 h-6 text-white" />
                  </div>
                  <span className="font-semibold text-lg truncate max-w-[200px]" title="kasimkachu755@gmail.com">kasimkachu755</span>
                  <span className="text-blue-200 text-sm">GitHub Repo Email</span>
                </a>

              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-900 text-gray-400 py-8 text-center border-t border-gray-800">
        <p>© {new Date().getFullYear()} Muhammed Khazim. All rights reserved.</p>
        <p className="mt-2 text-sm text-gray-500">B.Tech AI & ML Student @ Mentor College</p>
      </footer>
    </div>
  );
}
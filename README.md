# Agriculture-assistant-
Agriculture Assistant is a very useful app for farmers and students.
Skip to main content



















































Index.tsx

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
import { useState, useMemo } from "react";
import Header from "@/components/Header";
import SearchBar from "@/components/SearchBar";
import CropCard from "@/components/CropCard";
import { crops, searchCrops } from "@/data/crops";
import { Sprout, TrendingUp, Users, Leaf } from "lucide-react";
import { useLanguage } from "@/contexts/LanguageContext";

const Index = () => {
  const [searchQuery, setSearchQuery] = useState("");
  const { t } = useLanguage();

  const filteredCrops = useMemo(() => {
    if (!searchQuery.trim()) return crops;
    return searchCrops(searchQuery);
  }, [searchQuery]);

  return (
    <div className="min-h-screen bg-background">
      <Header />
      
      <main>
        {/* Hero Section */}
        <section className="relative overflow-hidden py-16 md:py-24">
          <div className="absolute inset-0 bg-gradient-hero opacity-5" />
          <div className="absolute top-20 left-10 w-64 h-64 bg-primary/10 rounded-full blur-3xl" />
          <div className="absolute bottom-10 right-10 w-96 h-96 bg-secondary/20 rounded-full blur-3xl" />
          
          <div className="container mx-auto px-4 relative">
            <div className="text-center max-w-3xl mx-auto mb-12">
              <div className="inline-flex items-center gap-2 px-4 py-2 bg-accent rounded-full text-sm font-medium text-accent-foreground mb-6 animate-fade-up">
                <Sprout className="w-4 h-4" />
                {t.badge}
              </div>
              <h1 className="text-4xl md:text-6xl font-extrabold text-foreground mb-6 animate-fade-up" style={{ animationDelay: "100ms" }}>
                {t.heroTitle}{" "}
                <span className="text-gradient">{t.heroHighlight}</span>{" "}
                {t.heroTitleEnd}
              </h1>
              <p className="text-lg text-muted-foreground mb-8 animate-fade-up" style={{ animationDelay: "200ms" }}>
                {t.heroDescription}
              </p>
              
              <div className="animate-fade-up" style={{ animationDelay: "300ms" }}>
                <SearchBar onSearch={setSearchQuery} />
              </div>
            </div>

            {/* Stats */}
            <div className="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-4xl mx-auto mt-16 animate-fade-up" style={{ animationDelay: "400ms" }}>
              {[
                { icon: Leaf, label: t.crops, value: "6+" },
                { icon: Sprout, label: t.seedVarieties, value: "24+" },
                { icon: TrendingUp, label: t.yieldTips, value: "30+" },
+

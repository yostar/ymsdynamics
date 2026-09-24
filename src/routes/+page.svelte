<script>
    import { base } from '$app/paths';
    let url = base + '/3d-lightbulb.jpeg';
</script>

<div style="background-image: url({url})" class="bg-cover fixed w-screen h-screen z-[-1] opacity-10 top-0 left-0"></div>

<div class="flex h-screen text-center font-thin ">
	<div class="m-auto">
	  
		<div class="text-7xl font-thin mb-12">
			
			<!--
				<img alt="YMS Dynamics" class="scale-75 -ml-1 sm:-ml-5 rounded-full bg-white py-11 shadow-2xl shadow-white" src="/favicon.png"/>
				//-->
				YMS Dynamics Inc.
	  </div>
	  
	  <p class="text-black/50 mb-3 text-2xl">Active Portfolio</p>
	  
	  <section class="my-4">

		<div class="grid grid-cols-2 md:grid-cols-5 gap-0.5">

			<div class="flex flex-col items-center gap-2">
				<a target="_blank" class="logo-item w-full px-4 py-6" href="https://www.busbud.com">
					<span class="flex items-center justify-center h-12 w-full">
						<img alt="Busbud" width="120" src="https://www.busbud.com/dscl/7.21.4/images/BrandLogo/LogoBusbud/LogoBusbud.svg#root"/>
					</span>
				</a>
				<span class="text-black/70 text-sm">Transportech</span>
			</div>

			<div class="flex flex-col items-center gap-2">
				<a target="_blank" class="logo-item w-full px-4 py-6" href="https://endorhealth.com">
					<span class="flex items-center justify-center h-12 w-full">
						<img alt="Endor Health" width="90" src="https://assets-global.website-files.com/64c93eafed962a0e3b78e374/64c94593cfde4926a7c26a34_endor.svg"/>
					</span>
				</a>
				<span class="text-black/70 text-sm">Healthtech</span>
			</div>

			<div class="flex flex-col items-center gap-2">
				<a target="_blank" class="logo-item w-full px-4 py-6" href="https://www.ether.fi">
					<span class="flex items-center justify-center h-12 w-full">
						<img alt="ether.fi" width="120" src="https://miro.medium.com/v2/resize:fit:362/1*adjpByaZZwyy4xRKqHkqLQ.png"/>
					</span>
				</a>
				<span class="text-black/70 text-sm">Crypto</span>
			</div>

			<div class="flex flex-col items-center gap-2">
				<a target="_blank" class="logo-item w-full px-4 py-6" href="https://vendingvillage.com">
					<span class="flex items-center justify-center h-12 w-full">
						<img width="140" alt="Vending Village" src="{base}/logo-words.png"/>
					</span>
				</a>
				<span class="text-black/70 text-sm">Marketplace</span>
			</div>

			<div class="flex flex-col items-center gap-2">
				<a target="_blank" class="logo-item w-full px-4 py-6" href="https://www.withtrusty.com">
					<span class="flex items-center justify-center h-12 w-full">
						<span style="background: #1e3432;padding:6px;border-radius: 6px;">
							<img width="90" alt="Trusty" src="https://cdn.prod.website-files.com/67f812f6d1d92485f503bbeb/6829ca22df908935fa524588_trusty-logo.svg"/>
						</span>
					</span>
				</a>
				<span class="text-black/70 text-sm">Fintech</span>
			</div>

		</div>

	</section>

	  <section class="mt-16">
		<a href="mailto:yoav@ymsdynamics.com" class="text-black/60 hover:text-black/90 transition-colors text-sm bg-white/60 hover:bg-white/80 backdrop-blur-sm px-4 py-2 rounded-full">inquiries</a>
	  </section>
	</div>


	<div class="absolute bottom-0 w-full p-8">
		&copy; {new Date().getFullYear()} YMS Dynamics Inc. All rights reserved.
	</div>
</div>